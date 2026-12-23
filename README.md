# Secure File Management System

A Flask-based file management application that uses MongoDB for user and file metadata, plus local storage for uploaded files. It includes login, logout, upload, dashboard, and authenticated download routes.

## Features

- Session-based user login and logout
- File uploads with sanitized filenames
- Per-user file listings
- Authenticated file downloads
- MongoDB-backed user and file metadata
- Jinja2 templates for the web interface

## Tech Stack

- Python 3
- Flask
- PyMongo
- MongoDB
- HTML
- Jinja2

## Repository Structure

- `simple_file_app.zip` - Source archive containing the application
- `LICENSE` - MIT license
- `README.md` - Project documentation

The ZIP archive contains:

- `simple_file_app/app.py` - Flask application and routes
- `simple_file_app/templates/` - Login, welcome, and dashboard templates
- `simple_file_app/static/` - Static assets

## Prerequisites

- Python 3.9 or later
- MongoDB running locally
- `pip`

## Setup

1. Extract the source archive:

   ```bash
   unzip simple_file_app.zip
   cd simple_file_app
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   ```

   Windows:

   ```bash
   .venv\Scripts\activate
   ```

   macOS/Linux:

   ```bash
   source .venv/bin/activate
   ```

3. Install the required packages:

   ```bash
   pip install flask pymongo
   ```

4. Configure MongoDB.

   The application currently connects to:

   ```text
   mongodb://Sample:2056@localhost:27017/
   ```

   Change the `MongoClient` connection string in `app.py` if your MongoDB host or credentials differ.

## Run the Application

```bash
python app.py
```

Open `http://127.0.0.1:5000` in a browser.

Demo credentials created by `app.py`:

| Username | Password |
| --- | --- |
| `user1` | `password1` |
| `user2` | `password2` |

## How It Works

1. A user signs in through the login page.
2. The dashboard allows uploading files.
3. Uploaded files are stored in a local `uploads/` directory.
4. Filename and owner metadata are stored in MongoDB.
5. Users can download only filenames associated with their session.

## Security Notice

This project is a learning/demo application. Before production use:

- Replace demo credentials and plaintext password storage with a secure authentication system.
- Hash passwords and use environment variables for secrets and database credentials.
- Restrict allowed file types and file sizes.
- Add CSRF protection and stronger authorization checks.
- Replace Flask's development server with a production WSGI server.

## License

This project is licensed under the [MIT License](LICENSE).
