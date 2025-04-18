# ERD Database Campaign Planner

![Cuplikan layar 2025-04-18 143151](src/Cuplikan%20layar%202025-04-18%20143151.png)

# Entity Relationship Diagram (ERD) – Project HIBIKI POINT

##  Entitas dan Relasi

### 1. `User` ↔ `Auth` (One-to-One)
- **Relasi:** Satu `User` hanya memiliki satu data `Auth`.
- **Implementasi:**
  ```js
  User.hasOne(Auth);
  Auth.belongsTo(User);
  ```
- **Keterangan:** Menyimpan data autentikasi secara terpisah.


### 2. `User` ↔ `Campaign` (Many-to-Many)
- **Relasi:** Banyak `User` bisa mengikuti banyak `Campaign`.
- **Tabel Relasi:** `UserCampaign`
- **Implementasi:**
  ```js
  User.belongsToMany(Campaign, { through: UserCampaign });
  Campaign.belongsToMany(User, { through: UserCampaign });
  ```


### 3. `Campaign` → `Task` (One-to-Many)
- **Relasi:** Satu `Campaign` memiliki banyak `Task`.
- **Implementasi:**
  ```js
  Campaign.hasMany(Task);
  Task.belongsTo(Campaign);
  ```


### 4. `Campaign` → `Report` (One-to-Many)
- **Relasi:** Satu `Campaign` memiliki banyak `Report`.
- **Implementasi:**
  ```js
  Campaign.hasMany(Report);
  Report.belongsTo(Campaign);
  ```


### 5. `Campaign` → `Attachment` (One-to-Many)
- **Relasi:** Satu `Campaign` memiliki banyak `Attachment`.
- **Implementasi:**
  ```js
  Campaign.hasMany(Attachment);
  Attachment.belongsTo(Campaign);
  ```


### 6. `Task` → `Attachment` (One-to-Many)
- **Relasi:** Satu `Task` memiliki banyak `Attachment`.
- **Implementasi:**
  ```js
  Task.hasMany(Attachment);
  Attachment.belongsTo(Task);
  ```



### 7. `User` → `Attachment` (One-to-Many)
- **Relasi:** Seorang `User` bisa mengunggah banyak `Attachment`.
- **Implementasi:**
  ```js
  User.hasMany(Attachment);
  Attachment.belongsTo(User);
  ```



### 8. `User` ↔ `Task` (Many-to-Many)
- **Relasi:** Banyak `User` bisa mengerjakan banyak `Task`.
- **Tabel Relasi:** `UserTask`
- **Implementasi:**
  ```js
  User.belongsToMany(Task, { through: UserTask });
  Task.belongsToMany(User, { through: UserTask });
  ```



