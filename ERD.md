# 🗄️ RoofRadar CMS - VOLLSTÄNDIGES ER-Diagramm

## 🎯 Komplettes Datenbank-Schema (27+ Tabellen)

Dieses Dokument zeigt **ALLE Tabellen** und **ALLE Beziehungen** visuell.

---

## 📊 Vollständiges ER-Diagramm (Mermaid)

```mermaid
erDiagram
    %% ===== AUTHENTICATION & USERS =====
    users ||--o| user_roles : "hat Rolle"
    users ||--o{ permissions : "hat Berechtigungen"
    users ||--o{ login_codes : "erstellt Codes"
    users ||--o{ login_codes : "Code verknüpft mit User"
    
    %% ===== CUSTOMERS =====
    customers ||--o{ customer_notes : "hat Notizen"
    customers ||--o{ quotes : "hat Angebote"
    customers ||--o{ orders : "hat Aufträge"
    customers ||--o{ projects : "hat Baustellen"
    customers ||--o{ invoices : "hat Rechnungen"
    
    users ||--o{ customers : "erstellt"
    
    %% ===== MATERIALS =====
    materials ||--o{ stock_movements : "Lagerbewegungen"
    materials ||--o{ quote_items : "in Angebot"
    materials ||--o{ order_items : "in Auftrag"
    materials ||--o{ project_materials : "verbraucht auf Baustelle"
    
    %% ===== EMPLOYEES =====
    employees ||--o{ employee_notes : "hat Notizen"
    employees ||--o{ employee_absences : "hat Abwesenheiten"
    employees ||--o{ employee_documents : "hat Dokumente"
    employees ||--o{ employee_trainings : "hat Schulungen"
    employees ||--o{ team_members : "Mitglied in Teams"
    employees ||--o| teams : "leitet Team"
    employees ||--o{ time_entries : "erfasst Stunden"
    employees ||--o{ daily_planning_employees : "eingeplant"
    
    users ||--o{ employee_notes : "erstellt Notiz"
    users ||--o{ employee_absences : "erstellt/genehmigt"
    users ||--o{ employee_documents : "lädt hoch"
    
    %% ===== TEAMS =====
    teams ||--o{ team_members : "hat Mitglieder"
    teams ||--o{ projects : "arbeitet an"
    teams ||--o{ daily_planning : "eingeplant"
    
    %% ===== VEHICLES =====
    vehicles ||--o{ vehicle_maintenance : "hat Wartungen"
    vehicles ||--o{ vehicle_fuel : "hat Tankungen"
    vehicles ||--o{ projects : "zugewiesen"
    vehicles ||--o{ daily_planning : "eingeplant"
    
    users ||--o{ vehicle_maintenance : "erfasst"
    users ||--o{ vehicle_fuel : "erfasst"
    
    %% ===== QUOTES (ANGEBOTE) =====
    quotes ||--o{ quote_items : "hat Positionen"
    quotes ||--o| orders : "wird zu Auftrag"
    
    users ||--o{ quotes : "erstellt"
    
    %% ===== ORDERS (AUFTRÄGE) =====
    orders ||--o{ order_items : "hat Positionen"
    orders ||--o{ projects : "wird zu Baustelle"
    orders ||--o{ invoices : "hat Rechnungen"
    
    users ||--o{ orders : "erstellt"
    
    %% ===== PROJECTS (BAUSTELLEN) =====
    projects ||--o{ project_complaints : "hat Reklamationen"
    projects ||--o{ project_materials : "verbraucht Material"
    projects ||--o{ project_inspections : "hat Kontrollen"
    projects ||--o{ time_entries : "hat Stunden"
    projects ||--o{ daily_planning : "hat Planungen"
    
    users ||--o{ projects : "erstellt"
    users ||--o{ project_complaints : "meldet/löst"
    users ||--o{ project_inspections : "führt Kontrolle durch"
    
    %% ===== TIME TRACKING =====
    users ||--o{ time_entries : "genehmigt"
    
    %% ===== INVOICES (RECHNUNGEN) =====
    invoices ||--o{ invoice_items : "hat Positionen"
    invoices ||--o{ payments : "hat Zahlungen"
    
    users ||--o{ invoices : "erstellt"
    
    %% ===== PAYMENTS =====
    users ||--o{ payments : "erfasst"
    
    %% ===== TODOS =====
    todos }o--|| users : "erstellt von"
    todos }o--|| users : "zugewiesen an"
    
    %% ===== DAILY PLANNING =====
    daily_planning ||--o{ daily_planning_employees : "hat Mitarbeiter"
    
    users ||--o{ daily_planning : "erstellt"
    
    %% ===== NOTIFICATIONS =====
    notification_logs }o--o| users : "versendet beim Login"
    notification_recipients }o--o{ users : "empfängt Benachrichtigungen"
    
    %% ===== TABELLEN-DEFINITIONEN =====
    
    users {
        int id PK
        string vorname
        string name
        string email UK
        string password_hash
        enum language
        boolean active
        timestamp created_at
    }
    
    user_roles {
        int id PK
        int user_id FK
        enum role "super_admin, admin, user"
        int granted_by FK
        timestamp granted_at
    }
    
    permissions {
        int id PK
        int user_id FK
        string module
        boolean can_create
        boolean can_read
        boolean can_update
        boolean can_delete
    }
    
    login_codes {
        int id PK
        string code UK
        int user_id FK
        int created_by FK
        boolean used
        timestamp used_at
        string device_info
        boolean active
    }
    
    customers {
        int id PK
        string customer_number UK
        string company_name
        string vorname
        string name
        string street
        string zip
        string city
        string phone
        string email
        text notes
        boolean dropbox_folder_created
        string dropbox_path
        int created_by FK
        timestamp created_at
    }
    
    customer_notes {
        int id PK
        int customer_id FK
        text note
        int created_by FK
        timestamp created_at
    }
    
    materials {
        int id PK
        string article_number UK
        string name_de
        string name_fr
        text description_de
        text description_fr
        string category
        string unit
        decimal price_purchase
        decimal price_sale
        decimal stock_current
        decimal stock_min
        string supplier
        boolean active
    }
    
    stock_movements {
        int id PK
        int material_id FK
        enum type "in, out, adjustment"
        decimal quantity
        string reference_type
        int reference_id
        text notes
        int performed_by FK
        timestamp performed_at
    }
    
    employees {
        int id PK
        string employee_number UK
        string vorname
        string name
        date birthdate
        string street
        string phone
        string email
        string work_phone
        string work_email
        string social_security_number
        string work_number
        date hire_date
        decimal hourly_rate
        enum rank "foreman, skilled_worker, worker, helper, temporary, apprentice, intern"
        boolean active
    }
    
    employee_notes {
        int id PK
        int employee_id FK
        enum type "complaint, positive, private"
        string title
        text note
        int created_by FK
        timestamp created_at
    }
    
    employee_absences {
        int id PK
        int employee_id FK
        enum type "vacation, sick"
        date start_date
        date end_date
        enum vacation_type "regular, unpaid, family, other"
        enum sick_type "official, unexcused"
        text notes
        boolean approved
        int approved_by FK
        int created_by FK
        timestamp created_at
    }
    
    employee_documents {
        int id PK
        int employee_id FK
        enum type "id_card, drivers_license, medical_exam, other"
        string file_name
        string dropbox_path
        date valid_until
        int uploaded_by FK
        timestamp uploaded_at
    }
    
    employee_trainings {
        int id PK
        int employee_id FK
        string type "Gabelstapler, Sicherheitsgurt, etc."
        date completed_at
        date valid_until
        string certificate_path
        text notes
    }
    
    teams {
        int id PK
        string name
        int leader_id FK
        boolean active
    }
    
    team_members {
        int id PK
        int team_id FK
        int employee_id FK
        timestamp joined_at
    }
    
    vehicles {
        int id PK
        string license_plate UK
        string brand
        string model
        int year
        string vin
        int mileage
        boolean active
    }
    
    vehicle_maintenance {
        int id PK
        int vehicle_id FK
        string type
        date date
        int mileage
        decimal cost
        text notes
        int performed_by FK
    }
    
    vehicle_fuel {
        int id PK
        int vehicle_id FK
        date date
        decimal liters
        decimal cost
        int mileage
        string station
        int created_by FK
    }
    
    quotes {
        int id PK
        string quote_number UK
        int customer_id FK
        date date
        date valid_until
        string title
        text description
        enum status "draft, sent, accepted, rejected, expired"
        decimal subtotal
        decimal tax_rate
        decimal total
        boolean dropbox_saved
        string dropbox_path
        int created_by FK
        timestamp created_at
    }
    
    quote_items {
        int id PK
        int quote_id FK
        int position
        int material_id FK
        text description_de
        text description_fr
        decimal quantity
        string unit
        decimal unit_price
        decimal total_price
    }
    
    orders {
        int id PK
        string order_number UK
        int quote_id FK
        int customer_id FK
        date date
        string title
        text description
        enum status "open, in_progress, completed, cancelled"
        decimal subtotal
        decimal total
        boolean dropbox_saved
        string dropbox_path
        int created_by FK
        timestamp created_at
    }
    
    order_items {
        int id PK
        int order_id FK
        int position
        int material_id FK
        text description_de
        text description_fr
        decimal quantity
        string unit
        decimal unit_price
        decimal total_price
    }
    
    projects {
        int id PK
        string project_number UK
        int order_id FK
        int customer_id FK
        string name
        string street
        string zip
        string city
        date start_date
        date end_date
        enum status "planned, active, completed, cancelled"
        int team_id FK
        int vehicle_id FK
        text notes
        int created_by FK
        timestamp created_at
    }
    
    project_complaints {
        int id PK
        int project_id FK
        string title
        text description
        enum category "quality, damage, delay, customer_request, other"
        enum status "open, in_progress, resolved, rejected"
        enum priority "low, medium, high, urgent"
        int reported_by FK
        timestamp reported_at
        int assigned_to FK
        int resolved_by FK
        timestamp resolved_at
        text resolution
    }
    
    project_materials {
        int id PK
        int project_id FK
        int material_id FK
        decimal quantity
        date date
        text notes
        int recorded_by FK
    }
    
    project_inspections {
        int id PK
        int project_id FK
        int inspector_id FK
        date inspection_date
        decimal duration_hours
        text findings
        string photos "Dropbox-Pfad"
        enum status "ok, issues_found, critical"
        boolean follow_up_required
        text notes
        timestamp created_at
    }
    
    time_entries {
        int id PK
        int employee_id FK
        int project_id FK
        date date
        time start_time
        time end_time
        decimal hours
        int break_minutes
        enum type "regular, overtime, travel, sick, vacation"
        text notes
        boolean approved
        int approved_by FK
        int created_by FK
        boolean auto_generated "Lazy Generation"
        string deviation_reason
        timestamp created_at
    }
    
    daily_planning {
        int id PK
        date date
        int project_id FK
        int team_id FK
        int vehicle_id FK
        text notes
        int created_by FK
        timestamp created_at
    }
    
    daily_planning_employees {
        int id PK
        int planning_id FK
        int employee_id FK
    }
    
    invoices {
        int id PK
        string invoice_number UK
        int order_id FK
        int customer_id FK
        date date
        date due_date
        string title
        text description
        enum status "draft, sent, paid, overdue, cancelled"
        decimal subtotal
        decimal tax_rate
        decimal total
        text payment_terms
        boolean dropbox_saved
        string dropbox_path
        int created_by FK
        timestamp created_at
    }
    
    invoice_items {
        int id PK
        int invoice_id FK
        int position
        text description_de
        text description_fr
        decimal quantity
        string unit
        decimal unit_price
        decimal total_price
    }
    
    payments {
        int id PK
        int invoice_id FK
        date date
        decimal amount
        enum method "bank_transfer, cash, card, check, other"
        string reference
        text notes
        int recorded_by FK
        timestamp created_at
    }
    
    todos {
        int id PK
        string familienname
        string name
        text notiz
        int status "1=Normal, 2=Dringend, 3=Erledigt"
        int erstellt_von FK
        int zugewiesen_an FK
        timestamp erstellt_am
        timestamp updated_at
    }
    
    notification_logs {
        int id PK
        date date UK
        int emails_sent
        timestamp sent_at
    }
    
    notification_recipients {
        int id PK
        enum notification_type "document_expiry, training_expiry, project_complaints, employee_complaints, critical_inspections"
        string email
        string name
        boolean active
        timestamp created_at
    }
```

---

## 🔗 Beziehungs-Übersicht (Kompakt)

### **👤 Authentication & Users**
```
users (1) ──── (1) user_roles
users (1) ──── (n) permissions
users (1) ──── (n) login_codes [erstellt]
users (1) ──── (1) login_codes [verknüpft]
```

### **👥 Customers**
```
customers (1) ──── (n) customer_notes
customers (1) ──── (n) quotes
customers (1) ──── (n) orders
customers (1) ──── (n) projects
customers (1) ──── (n) invoices
```

### **📦 Materials**
```
materials (1) ──── (n) stock_movements
materials (1) ──── (n) quote_items
materials (1) ──── (n) order_items
materials (1) ──── (n) project_materials
```

### **👷 Employees**
```
employees (1) ──── (n) employee_notes
employees (1) ──── (n) employee_absences
employees (1) ──── (n) employee_documents
employees (1) ──── (n) employee_trainings
employees (1) ──── (n) team_members
employees (1) ──── (1) teams [als leader_id]
employees (1) ──── (n) time_entries
employees (1) ──── (n) daily_planning_employees
```

### **👥 Teams**
```
teams (1) ──── (n) team_members
teams (1) ──── (n) projects
teams (1) ──── (n) daily_planning
```

### **🚗 Vehicles**
```
vehicles (1) ──── (n) vehicle_maintenance
vehicles (1) ──── (n) vehicle_fuel
vehicles (1) ──── (n) projects
vehicles (1) ──── (n) daily_planning
```

### **💰 Geschäftsprozess (HAUPTFLUSS)**
```
customers (1) ──── (n) quotes
  ↓
quotes (1) ──── (n) quote_items
quotes (1) ──── (1) orders [umgewandelt]
  ↓
orders (1) ──── (n) order_items
orders (1) ──── (n) projects
  ↓
projects (1) ──── (n) project_complaints
projects (1) ──── (n) project_materials
projects (1) ──── (n) project_inspections
projects (1) ──── (n) time_entries
projects (1) ──── (n) daily_planning
  ↓
orders (1) ──── (n) invoices
  ↓
invoices (1) ──── (n) invoice_items
invoices (1) ──── (n) payments
```

### **⏱️ Time Tracking**
```
employees (1) ──── (n) time_entries
projects (1) ──── (n) time_entries
users (1) ──── (n) time_entries [genehmigt]
```

### **📅 Daily Planning**
```
daily_planning (n) ──── (1) projects
daily_planning (n) ──── (1) teams
daily_planning (n) ──── (1) vehicles
daily_planning (1) ──── (n) daily_planning_employees
employees (1) ──── (n) daily_planning_employees
```

### **📧 Notifications**
```
notification_logs → Verhindert mehrfaches Senden am Tag
notification_recipients → Empfänger pro Benachrichtigungs-Typ
```

### **📋 ToDo**
```
todos (n) ──── (1) users [erstellt_von]
todos (n) ──── (1) users [zugewiesen_an]
```

---

## 📊 Visuelle Darstellung (Haupt-Geschäftsprozess)

```
┌─────────────┐
│   KUNDE     │
│  customers  │
└──────┬──────┘
       │ (1:n)
       ↓
┌─────────────┐         ┌──────────────┐
│   ANGEBOT   │────────▶│ quote_items  │
│   quotes    │ (1:n)   └──────────────┘
└──────┬──────┘
       │ (1:1 optional)
       ↓
┌─────────────┐         ┌──────────────┐
│   AUFTRAG   │────────▶│ order_items  │
│   orders    │ (1:n)   └──────────────┘
└──────┬──────┘
       │ (1:n)
       ↓
┌─────────────┐         ┌──────────────────────┐
│  BAUSTELLE  │────────▶│ project_complaints   │
│  projects   │ (1:n)   ├──────────────────────┤
│             │────────▶│ project_materials    │
│             │ (1:n)   ├──────────────────────┤
│  team_id    │────────▶│ project_inspections  │
│  vehicle_id │ (1:n)   ├──────────────────────┤
└──────┬──────┘────────▶│ time_entries         │
       │                ├──────────────────────┤
       │                │ daily_planning       │
       │                └──────────────────────┘
       │ (Auftrag 1:n Rechnungen)
       ↓
┌─────────────┐         ┌──────────────┐
│  RECHNUNG   │────────▶│ invoice_items│
│  invoices   │ (1:n)   └──────────────┘
└──────┬──────┘
       │ (1:n)
       ↓
┌─────────────┐
│  ZAHLUNGEN  │
│  payments   │
└─────────────┘
```

---

## 🔄 Mitarbeiter-Verwaltung (Detailliert)

```
┌──────────────┐
│  MITARBEITER │
│  employees   │
└───────┬──────┘
        │
        ├──▶ employee_notes (1:n)
        │    ├─ complaint (Reklamationen)
        │    ├─ positive (Lob)
        │    └─ private (nur Super-Admin)
        │
        ├──▶ employee_absences (1:n)
        │    ├─ vacation (Urlaub)
        │    │   ├─ regular
        │    │   ├─ unpaid
        │    │   ├─ family
        │    │   └─ other
        │    └─ sick (Krankmeldung)
        │        ├─ official
        │        └─ unexcused
        │
        ├──▶ employee_documents (1:n)
        │    ├─ id_card (Ausweis)
        │    ├─ drivers_license (Führerschein)
        │    ├─ medical_exam (Arbeitsmed.)
        │    └─ other
        │
        ├──▶ employee_trainings (1:n)
        │    ├─ Gabelstapler
        │    ├─ Sicherheitsgurt
        │    ├─ Erste Hilfe
        │    ├─ Höhenarbeit
        │    └─ etc.
        │
        ├──▶ team_members (1:n)
        │    └─ teams (n:1)
        │
        ├──▶ time_entries (1:n)
        │    ├─ auto_generated = TRUE (Lazy)
        │    └─ deviation_reason
        │
        └──▶ daily_planning_employees (1:n)
             └─ daily_planning (n:1)
                 ├─ projects (n:1)
                 ├─ teams (n:1)
                 └─ vehicles (n:1)
```

---

## 📧 E-Mail-Benachrichtigungen

```
┌──────────────────────┐
│ notification_logs    │ ← Verhindert mehrfaches Senden
│ (date UNIQUE)        │
└──────────────────────┘

┌──────────────────────┐
│notification_recipients│ ← Admin verwaltet Empfänger
├──────────────────────┤
│ notification_type:   │
│  • document_expiry   │ → steve@..., hr@...
│  • training_expiry   │ → steve@..., hr@...
│  • project_complaints│ → steve@..., ralph@...
│  • employee_complaints│ → steve@... (nur Super-Admin)
│  • critical_inspections│ → steve@..., ralph@..., office@...
└──────────────────────┘

Beim ersten Login:
1. Prüfe notification_logs (heute schon versendet?)
2. Lade Empfänger aus notification_recipients
3. Sende E-Mails: [RoofRadar] [Typ] Beschreibung
4. Erstelle notification_logs Eintrag
```

---

## 📋 Tägliches Planning

```
┌──────────────────┐
│ daily_planning   │
├──────────────────┤
│ date             │ ← Für welchen Tag?
│ project_id   (FK)│ ← Welche Baustelle?
│ team_id      (FK)│ ← Welches Team? (optional)
│ vehicle_id   (FK)│ ← Welches Fahrzeug? (optional)
└────────┬─────────┘
         │ (1:n)
         ↓
┌──────────────────────────┐
│ daily_planning_employees │ ← Einzelne Mitarbeiter
├──────────────────────────┤  (wenn kein Team)
│ planning_id         (FK) │
│ employee_id         (FK) │
└──────────────────────────┘
```

---

## 🔑 Wichtigste Beziehungen (Zusammenfassung)

| Von → Zu | Beziehung | Beschreibung |
|----------|-----------|--------------|
| `customers` → `quotes` | 1:n | Kunde hat mehrere Angebote |
| `quotes` → `orders` | 1:0..1 | Angebot wird zu max. 1 Auftrag |
| `orders` → `projects` | 1:n | Auftrag wird zu Baustellen |
| `projects` → `invoices` | n:1 | Baustelle → Rechnungen via order_id |
| `employees` → `time_entries` | 1:n | Mitarbeiter erfasst Stunden |
| `projects` → `time_entries` | 1:n | Stunden für Baustelle |
| `employees` → `teams` | n:1 (via team_members) | Mitarbeiter in Team |
| `teams` → `projects` | 1:n | Team arbeitet an Baustellen |
| `vehicles` → `projects` | 1:n | Fahrzeug für Baustellen |
| `users` → `todos` | 1:n (erstellt_von) | User erstellt ToDos |
| `users` → `todos` | 1:n (zugewiesen_an) | User bekommt ToDos |

---

## 📈 Statistik: Tabellen-Übersicht

| Kategorie | Tabellen | Anzahl |
|-----------|----------|--------|
| **Authentication** | users, user_roles, permissions, login_codes | 4 |
| **Customers** | customers, customer_notes | 2 |
| **Materials** | materials, stock_movements | 2 |
| **Employees** | employees, employee_notes, employee_absences, employee_documents, employee_trainings, teams, team_members | 7 |
| **Vehicles** | vehicles, vehicle_maintenance, vehicle_fuel | 3 |
| **Geschäftsprozess** | quotes, quote_items, orders, order_items, projects, project_complaints, project_materials, project_inspections, invoices, invoice_items, payments | 11 |
| **Time & Planning** | time_entries, daily_planning, daily_planning_employees | 3 |
| **ToDo** | todos | 1 |
| **Notifications** | notification_logs, notification_recipients | 2 |
| **GESAMT** | | **35 Tabellen** |

---

**Erstellt:** 2025-01-09  
**Version:** 1.0 (komplett)  
**Autor:** AI Assistant für Toitures GOERENS

**Hinweis:** Dieses Diagramm kann in GitHub, VS Code (Mermaid Extension), Obsidian, oder anderen Markdown-Editoren mit Mermaid-Support visualisiert werden.

