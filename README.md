<div align="center">

# Sales & Inventory Management System (POS)

**Full-stack PHP web application built with CodeIgniter 4 and MySQL featuring session authentication, AJAX sales checkout, PDF receipt generation, and multi-format reporting.**

<p>
  <img src="https://img.shields.io/badge/PHP-8.1%2B-777BB4?logo=php&logoColor=white" alt="PHP 8.1+" />
  <img src="https://img.shields.io/badge/CodeIgniter-4-EF4223?logo=codeigniter&logoColor=white" alt="CodeIgniter 4" />
  <img src="https://img.shields.io/badge/Database-MySQL-4479A1?logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/PDF-Dompdf%203.1-B91C1C" alt="Dompdf" />
  <img src="https://img.shields.io/badge/Excel-PhpSpreadsheet%205.3-1D6F42" alt="PhpSpreadsheet" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-F59E0B" alt="MIT License" /></a>
</p>

</div>

---

## Architecture

```mermaid
flowchart TD
    REQ["HTTP Request"] --> AUTH["Login / Auth Filter<br/>(app/Config/Routes.php)"]
    AUTH --> CTRL["MVC Controllers<br/>Dashboard · Productos · Clientes · Usuarios · Ventas · Perfil · Reportes"]
    CTRL --> MOD["Models<br/>ProductoModel · ClienteModel · UsuarioModel · VentaModel · DetalleVentaModel"]
    MOD --> DB[("MySQL Database<br/>(MySQLi Driver)")]
    CTRL --> OUT["Views & Document Exporters<br/>HTML · Dompdf (PDF Receipts & Reports) · PhpSpreadsheet (Excel / CSV)"]
```

---

## Key Features

- **Session Authentication & Protected Routes:** Dedicated login/logout flow guarded by an `auth` route filter protecting all business endpoints.
- **Dashboard & User Profile:** Central overview (`Dashboard`) and password update management (`Perfil`).
- **Inventory, Client & User CRUD:** Complete management modules for products (`Productos`), customers (`Clientes`), and staff accounts (`Usuarios`).
- **Sales Checkout & History:** Register sales with live **AJAX price lookups** (`/ventas/precio_producto/:id`), maintain detailed sales history (`VentaModel` + `DetalleVentaModel`), and generate printable **PDF receipts (`Boletas`)** via **Dompdf**.
- **Multi-Format Reporting:** Export business reports in **HTML**, **PDF** (`Dompdf`), **Excel** (`PhpSpreadsheet`), and **CSV**.

---

## Route Overview (`app/Config/Routes.php`)

| Area | Routes | Access |
| --- | --- | --- |
| **Auth** | `GET /`, `POST /login/acceder`, `GET /salir` | Public |
| **Dashboard** | `GET /dashboard` | Protected (`auth`) |
| **Products** | `GET /productos`, `nuevo`, `editar/:id`, `borrar/:id`, `POST guardar`, `actualizar` | Protected (`auth`) |
| **Clients** | `GET /clientes`, `nuevo`, `editar/:id`, `borrar/:id`, `POST guardar`, `actualizar` | Protected (`auth`) |
| **Users** | `GET /usuarios`, `nuevo`, `editar/:id`, `borrar/:id`, `POST guardar`, `actualizar` | Protected (`auth`) |
| **Sales & Receipts** | `GET /ventas`, `historial`, `precio_producto/:id` (AJAX), `generarBoleta/:id` (PDF), `POST /ventas/guardar` | Protected (`auth`) |
| **Reports** | `GET /reportes/html`, `/pdf`, `/excel`, `/csv` | Protected (`auth`) |
| **Profile** | `GET /perfil`, `POST /perfil/actualizar` | Protected (`auth`) |

---

## Local Setup

### Prerequisites

- **PHP 8.1+** with `intl`, `mbstring`, and `mysqli` extensions enabled
- **Composer**
- **MySQL / MariaDB**

### Installation

```bash
git clone https://github.com/JordanSoncco/sistema_ventas.git
cd sistema_ventas
composer install
cp env .env
```

Configure `app.baseURL` and your MySQL connection inside `.env`:

```ini
app.baseURL = 'http://localhost:8080/'

database.default.hostname = localhost
database.default.database = sistema_ventas
database.default.username = root
database.default.password =
database.default.DBDriver = MySQLi
database.default.port = 3306
```

Start the development server:

```bash
php spark serve
```

> **Note:** For production web servers (Apache/Nginx), point the document root strictly to the `public/` directory.

---

## License

Built on **CodeIgniter 4** and distributed under the **MIT** License. See [LICENSE](LICENSE) for details.
