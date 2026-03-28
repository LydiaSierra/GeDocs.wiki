# API ENDPOINTS

---

## USERS API

### View all users
> If the user has the "Admin" role, they can see all users. If the role is Instructor, they can only see "Apprentices".

**METHOD:** `GET`
```
/api/users
```

### View a user
**METHOD:** `GET`
```
/api/users/{id del usuario}
```

### Create User
**METHOD:** `POST`
```
/api/users/
```
> The role is automatically assigned as Apprentice. Only the administrator can create users.
```json
{
    "type_document": "CC",
    "document_number": "109600652",
    "name": "Usuario creado a mano",
    "email": "usuariocreado@gmail.com",
    "password": "password"
}
```

### Update user
**METHOD:** `PUT`
```
/api/users/{id del usuario}
```

### Change user status (active or pending)
**METHOD:** `PUT`
```
/api/users/status/{id del usuario}/{estado}
```

### Eliminar usuario
**METHOD:** `DELETE`
```
/api/users/{id del usuario}
```

### Filter Users
> Can be filtered only by `name`, `email`, `document_number`, `technical_sheet`

**METHOD:** `GET`
```
/api/users/filter?{nombre del filtro}={valor del filtro}
```

**Example:**
```
/api/users/filter?document_number=102030
```

**Search by multiple filters:**
```
/api/users/filter?document_number=102030&email=andres@gmail.com&name=andres
```

---

## FILES AND FOLDERS API (GeDocs)

### 1. Explorer and Navigation

#### `GET /explorer`
Main endpoint to load the structure of files and folders.

**Query Params:**
- `sheet_id` (Optional): Technical sheet ID.
- `folder_id` (Optional): Current folder ID. If null, shows root folders (years).
- `search` (Optional): Search term for global filtering.

**Response:** Renders the `Explorer` view via Inertia with the `folders` and `files` objects.

---

### 2. Folder Management

#### `POST /folders`
Creates a new folder.
- **Body (JSON):** `name`, `parent_id`, `sheet_number_id`, `folder_code`.

#### `PUT /folders/{folderId}`
Updates or renames an existing folder.
- **Body (JSON):** `name`, `folder_code`.

#### `POST /folders/move-mixed`
Moves a selection of folders and files to a new location.
- **Body (JSON):** `target_folder_id`, `folders` (array of IDs), `files` (array of IDs).

---

### 3. File Management

#### `POST /folders/{id}/upload`
Uploads one or more files to a specific folder.
- **Body (Multipart/Form-Data):** `files[]` (array of files).
- **Special Logic:**
  - Generates a sequential code (`file_code`) based on the global maximum.
  - Generates a SHA256 hash of the content.
  - Renames the file on disk: `YEAR-Ex-COD-SEQ-HASH-OriginalName.pdf`.

#### `GET /folders/file/download/{id}`
Downloads a specific file.

#### `POST /folders/download-mixed-zip`
Compresses and downloads a mixed selection of folders and files as a ZIP file.

---

### 4. Trash System

#### `POST /folders/delete-mixed`
Performs a "logical delete" (moves to trash) by deactivating the `active` flag.
- **Body (JSON):** `folders` (array of IDs), `files` (array of IDs).

#### `POST /folders/restore-mixed`
Restores items from the trash by reactivating the `active` flag.

#### `GET /folders/archived`
Lists all items currently in the trash (`active = false`).

---

### Data Structure (File Model)

| Field | Description |
|---|---|
| `name` | Standardized visible name |
| `file_code` | Consecutive code (e.g., `008`) |
| `hash` | SHA256 hash for integrity verification |
| `path` | Physical path in storage |
| `folder_id` | Reference to the containing folder |

---

## SHEETS API

### List all sheets
> Retrieves the sheets associated with the authenticated user based on their role (Instructor / Apprentices).

**METHOD:** `GET`
```
/sheetsNumber
```

**Successful Response (200 OK):**
```json
{
  "message": "Fichas encontradas",
  "fichas": [
    {
      "id": 1,
      "number": "3002085",
      "active": 1,
      "state": "active",
      "created_at": "2025-12-15T10:00:00.000000Z"
    }
  ]
}
```

**Error (404):**
```json
{
  "status": "error",
  "message": "El usuario no tiene fichas asignadas"
}
```

### Search Sheet by Number
**METHOD:** `GET`
```
/api/sheets/{numero_de_la_ficha}
```

**Example:**
```
/api/sheets/2578
```

**Successful Response (200 OK):**
```json
{
  "success": true,
  "message": "Ficha encontrada exitosamente",
  "sheet": [...]
}
```

### Create a New Sheet (Admin Only)
**METHOD:** `POST`
```
/sheets
```

**Body:**
```json
{
  "number": "3002085"
}
```

**Successful Response (200 OK):**
```json
{
  "number": "3002085",
  "dependencies": {
    "name": "Ventanilla unica",
    "id": 2
  }
}
```

### Update a Sheet (Admin Only)
**METHOD:** `PUT`
```
/sheets/{id}
```

**Body:**
```json
{
  "name": "3002086",
  "Active": 1,
  "state": "active"
}
```

**Successful Response (200 OK):**
```json
{
  "success": true,
  "message": "Ficha actualizada con exito"
}
```

**Error (404):**
```json
{
  "success": false,
  "message": "Ficha no encontrada"
}
```

### Delete a Sheet (Admin Only)
**METHOD:** `DELETE`
```
/api/sheets/{id_de_la_ficha}
```

**Response**
```json
{
  "success": true,
  "message": "Ficha eliminada con exito"
}
```

### Add a User to a Sheet

**Validation Rules:**
- **500:** Users with the `Admin` role cannot be added.
- **403:** An Instructor cannot modify sheets they are not assigned to.
- **409:** Cannot add a user who is already linked to the sheet.

**METHOD:** `POST`
```
/api/sheets/add/user/{numero_ficha}/{id_usuario}
```

**Example:**
```
/api/sheets/add/user/2578923/15
```

**Successful Response:**
```json
{
  "success": true,
  "message": "Usuario agregado correctamente a la ficha"
}
```

**Common Errors:**
1. Sheet not found → 404
2. User not found → 404
3. User already assigned to the sheet → 409
4. Instructor without permission for this sheet → 403
5. Cannot add an Admin → 500

### Remove a user from a sheet (Admin Only)
**METHOD:** `DELETE`
```
/api/sheets/delete/user/{numero_ficha}/{id_usuario}
```

**Example:**
```
/api/sheets/delete/user/2578923/15
```

**Successful Response:**
```json
{
  "success": true,
  "message": "Usuario eliminado de la ficha con exito"
}
```

**Errors:**
1. Sheet not found → 404
2. User does not belong to the sheet → 404

---

## PQR API

### 1.1 List PQs
**METHOD:** `GET /api/pqrs` *(Authentication Required)*

Retrieves the list of PQRs filtered according to the user's role.

**Query Params:**
- `archived` (boolean, optional): `true` to view archived, `false` for inbox.

**Response (200 OK):**
```json
{
  "data": [
    {
      "id": 1,
      "sender_name": "Juan Perez",
      "affair": "Falla en plataforma",
      "request_type": "Queja",
      "state": false,
      "response_status": "pending",
      "created_at": "2024-03-21T..."
    }
  ],
  "message": "PQR obtenidas exitosamente"
}
```

### 1.2 Create a PQR
**METHOD:** `POST /api/pqrs` *(Public Access)*

**Body (Multipart/Form-Data):**
- `sender_name` (string, required): Name of the sender.
- `affair` (string, required): Subject.
- `description` (string, required): Request details.
- `request_type` (string, required): `Peticion`, `Queja`, `Reclamo`, `Sugerencia`, `Otro`.
- `number` (string, required): Related technical sheet number.
- `document_type` (string, required): `CC`, `TI`, `CE`.
- `document` (string): Identification number.
- `email` (string): Email for notifications.
- `attachments[]` (files): Attached files (pdf, docx, jpg, png). Max 5MB each.
- `dependency_id` (int, optional): ID of the target dependency.

**Response (201 Created):**
```json
{
  "data": { "id": 45, "sender_name": "Juan Perez" },
  "message": "PQR creada exitosamente"
}
```

### 1.3 Finalize and Close PQR
**METHOD:** `POST /api/pqr/{id}/finalize` *(Requires Authentication)*

**Body (Multipart/Form-Data):**
- `response_message` (string, required): Closing message (min 10 characters).
- `attachments[]` (files): Final support documents.

**Response (200 OK):**
```json
{
  "data": { "id": 1, "response_status": "closed", "state": true },
  "message": "PQR finalizada y cerrada exitosamente"
}
```

---

## COMMUNICATIONS

### 2.1 Create Communication (Admin Response)
**METHOD:** `POST /api/pqr/{id}/comunicaciones` *(Requires Authentication)*

**Body:**
- `message` (string, required): Message content.
- `requires_response` (boolean): If `true`, generates a response link for the user.
- `attachments[]` (files): Attached files.

**Response (201 Created):**
```json
{
  "data": { "id": 10, "message": "...", "attached_supports": [] },
  "response_url": "http://.../pqr/responder/generated-uuid",
  "message": "Communication sent successfully"
}
```json
{
  "data": { "id": 10, "message": "...", "attached_supports": [] },
  "response_url": "http://.../pqr/responder/uuid-generado",
  "message": "Comunicación enviada exitosamente"
}
```

### 2.2 Process User Response
**METHOD:** `POST /api/pqr/responder/{uuid}` *(Public Access via UUID)*

**Body:**
- `message` (string, required): Response text.
- `attachments[]` (files): Supporting files.

**Response (201 Created):**
```json
{
  "message": "Respuesta enviada exitosamente"
}
```

---

## PDF GENERATION

### `POST /api/pdf/generate-response` *(Requires Authentication)*

Generates an official PDF letter with a validation QR code and merges supporting files.

**Libraries Used:**
- **DomPDF** (`barryvdh/laravel-dompdf`): Renders the Blade template to PDF.
- **PDFMerger** (`webklex/laravel-pdfmerger`): Merges the main PDF with the `support_files`.

**Body (Multipart/Form-Data):**

| Field | Description |
|---|---|
| `pqr_id` | Required |
| `folder_id` | To save in the explorer |
| `codigo`, `fecha`, `lugar` | Header |
| `tratamiento`, `nombres`, `cargo`, `empresa`, `direccion`, `ciudad` | Recipient |
| `asunto`, `saludo`, `texto` | Content |
| `despedida1` to `despedida3`, `firma_nombres`, `firma_cargo`, `footer_text` | Signature and closing |
| `logo_file` | Logo image (PNG/JPG) |
| `signature_file` | Signature image |
| `support_files[]` | Additional PDFs to attach |

**Process Flow:**
1. Generate the base PDF (Letter).
2. Generate a QR code pointing to the download URL.
3. Merge the base PDF with the `support_files`.
4. Store the result in `storage/app/public/pdf_responses/`.
5. Register the file as support of type `ENV` (Sent) in the database.
6. Notify the user via email with the attached document.

**Response (200 OK):**
```json
{
  "message": "Respuesta enviada y PDFs fusionados exitosamente.",
  "pdf_url": "http://localhost:8000/storage/pdf_responses/PREFIJO-2024-045.pdf",
  "pqr_status": "responded"
}
```

---

## QR GENERATION

### `GET /qrcode`

Creates a PNG image of the QR code pointing to the specified URL. The image is saved in `storage/qrcodes`.

**Body:**
```json
{
  "url": "URL a la que dirige el QR",
  "file_name": "nombre del archivo png"
}
```

---

## NOTIFICATIONS API

> All notifications are associated with the authenticated user. All endpoints require `auth:sanctum`.

### Get all notifications
```
/api/notifications
```

**Response:**
```json
{
  "success": true,
  "notifications": [...]
}
```

### Get Unread Notifications Only
**METHOD:** `GET`
```
/api/notifications/filter/unread
```

### Get Read Notifications Only
**METHOD:** `GET`
```
/api/notifications/filter/read
```

### Get a Specific Notification
**METHOD:** `GET`
```
/api/notifications/{id}
```

**Errors:**
1. 404: Notification not found for this user.
### Marcar una notificación como leída
**METHOD:** `POST`
```
/api/notifications/{id}/mark-as-read
```

**Response:**
```json
{
  "success": true,
  "notifications": {}
}
```

**Errors:**
1. 404: The notification does not belong to the user or does not exist.

---

## Important Notification Rules

- Only notifications of the authenticated user can be viewed.
- It is not possible to access notifications of other users.
- Notifications are returned in descending order by date.
- A notification that has already been read cannot be marked as unread again.

---

## Common Error Messages

| Code | Message | Cause |
|---|---|---|
| **404** | PQR not found | The provided ID does not exist in the database. |
| **422** | This PQR has already been responded to | Attempted to respond to a closed or already handled PQR. |
| **410** | This link has expired | The response UUID exceeded the time limit (7 days). |
| **500** | Error generating the response | Internal DomPDF failure or insufficient disk write permissions. |