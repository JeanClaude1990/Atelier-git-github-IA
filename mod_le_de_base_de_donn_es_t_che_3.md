# Modèle de Base de Données — Structure Relationnelle et Règles d'Intégrité

## 1. Vue d'Ensemble des Relations
```text
[organizations] 1---* [doctor_profiles] 1---* [doctor_credentials]
       |                      |
       |                      +---* [availability_slots] 1---0..1 [appointments]
       |                                                                |
[users] 1---0..1 [patient_profiles] 1-----------------------------------+
  |                                                                     |
  +---* [pharmacy_staff] *---1 [pharmacies] 1---* [prescriptions] *-----+
                                                        |               |
                                               [consultations] 1--------+
                                                        |
                                               [medical_documents]
```

## 2. Dictionnaire des Entités Principales

| Entité / Table | Champs clés | Contraintes et Règles Métier |
| :--- | :--- | :--- |
| **`users`** | `id (PK)`, `phone_e164`, `email`, `password_hash`, `role` (`patient`, `doctor`, `pharmacy_staff`, `admin`), `status`, `created_at` | `phone_e164` unique ; authentification renforcée pour les comptes professionnels et administrateurs. |
| **`organizations`** | `id (PK)`, `parent_id (FK -> organizations)`, `type` (`independent`, `cabinet`, `clinic`, `network`), `name`, `country_code`, `city`, `subscription_plan`, `status` | `parent_id` permet de rattacher des cliniques/cabinets à un réseau de santé. |
| **`patient_profiles`** | `id (PK)`, `user_id (FK unique)`, `first_name`, `last_name`, `birth_date`, `sex`, `emergency_contact` | Accès limité au patient et aux praticiens impliqués dans sa prise en charge. |
| **`doctor_profiles`** | `id (PK)`, `user_id (FK unique)`, `organization_id (FK)`, `specialty`, `license_number`, `verification_status` (`pending`, `verified`, `rejected`, `suspended`), `verified_by (FK)`, `verified_at` | **Règle bloquante :** `verification_status = 'verified'` obligatoire pour apparaître dans la recherche et prescrire. |
| **`doctor_credentials`** | `id (PK)`, `doctor_id (FK)`, `doc_type` (`id_card`, `diploma`, `order_certificate`), `storage_key`, `review_status`, `reviewer_notes` | Fichiers stockés en compartiment privé chiffré ; consultation tracée dans `audit_logs`. |
| **`pharmacies`** | `id (PK)`, `name`, `license_number`, `city`, `district`, `address`, `status` (`pending`, `active`, `suspended`) | Reliée aux comptes opérateurs d'officine via `pharmacy_staff`. |
| **`availability_slots`** | `id (PK)`, `doctor_id (FK)`, `organization_id (FK)`, `start_at`, `end_at`, `mode` (`teleconsultation`, `home_visit`), `status` (`available`, `locked`, `booked`, `cancelled`) | Unicité/non-chevauchement des créneaux d'un même médecin ; `home_visit` désactivé en MVP. |
| **`appointments`** | `id (PK)`, `slot_id (FK unique)`, `patient_id (FK)`, `doctor_id (FK)`, `organization_id (FK)`, `mode`, `status` (`pending_payment`, `confirmed`, `in_progress`, `completed`, `cancelled`, `no_show`), `cancellation_reason` | Passage à `confirmed` uniquement après `payments.status = 'succeeded'`. |
| **`payments`** | `id (PK)`, `appointment_id (FK)`, `provider` (`wave`, `orange_money`), `amount_xof`, `platform_fee_xof`, `provider_tx_ref`, `idempotency_key`, `status` (`initiated`, `pending`, `succeeded`, `failed`, `expired`, `refunded`) | `idempotency_key` et `provider_tx_ref` uniques pour prévenir tout double traitement webhook. |
| **`consultations`** | `id (PK)`, `appointment_id (FK unique)`, `session_room_id`, `started_at`, `ended_at`, `network_fallback_used`, `clinical_summary_encrypted` | Chiffrement des données cliniques au repos. |
| **`medical_documents`** | `id (PK)`, `consultation_id (FK)`, `patient_id (FK)`, `doc_type` (`medical_report`, `prescription_pdf`), `storage_key`, `sha256_hash` | Empreinte `sha256_hash` garantissant l'intégrité du document ; accès via URL signée temporaire. |
| **`prescriptions`** | `id (PK)`, `consultation_id (FK)`, `doctor_id (FK)`, `patient_id (FK)`, `pharmacy_id (FK)`, `verification_code`, `payload_encrypted`, `signature_hash`, `status` (`issued`, `received`, `preparing`, `ready`, `dispensed`, `rejected_unavailable`) | Chaque changement de statut notifie le patient et alimente `audit_logs`. |
| **`audit_logs`** | `id (PK)`, `actor_user_id`, `actor_role`, `organization_id`, `action`, `entity_type`, `entity_id`, `metadata_json`, `created_at` | Journal immuable (`APPEND-ONLY`) sans modification ni suppression possible. |