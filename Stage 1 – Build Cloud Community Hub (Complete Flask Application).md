# **Stage 1 – Build Cloud Community Hub (Complete Flask Application)**



Development phase started

AWS region: us-east-1



We will now start implementing the actual application.

Since your AWS account was created after July 15, 2025, and Docker is not installed, I recommend a slightly adjusted approach:

1. Develop and test the application locally on Windows.
2. Use SQLite temporarily for local development.
3. Keep SQLAlchemy compatible with MySQL so we can migrate to AWS RDS later.
4. Install Docker when the application is ready for containerization.
5. Deploy the application on EC2.
6. Integrate S3 and RDS.
7. Automate everything with Terraform and GitHub Actions.

**Why SQLite first?** You don't need to install Docker or MySQL just to begin developing. We'll use the same application models and ORM when we switch to RDS MySQL.

## **1. What we will complete in Stage 1**

## **Cloud Community Hub**

[IT Community Dashboard UI by Tetiana Yaremenko on Dribbble](https://images.openai.com/static-rsc-4/BCMrKkXhOIn3jPUL9_26odmCYuVoYBxG8hEOIyL8KeuDb9fjyKH-CEDWa4JzPt0vtV9_sk9gAue0XJQn_56r6L9U9UJFoRSJnM7rG8rONqFSOo4wZihgo35_MJiJyfxMKYfSnGGz6VSiq-f9wymABCjCXNGMCkIPIDB2oXBlK0o?purpose=inline)

[dribbble.com](https://dribbble.com/shots/25933879-IT-Community-Dashboard-UI?utm_source=chatgpt.com)

**Registration**

Students and professionals

**Authentication**

Secure login and logout

**Dashboard**

Personal activity and posts

**Technical posts**

Create, edit and delete articles

**Database**

SQLite – local development

**Backend**

Python Flask

**ORM**

SQLAlchemy

Stage 1 will include:

| Feature                  | Status in this stage |
| ------------------------ | -------------------- |
| User registration        | Build                |
| Login / Logout           | Build                |
| Password hashing         | Build                |
| User profile information | Build                |
| Technical posts          | Build                |
| Categories               | Build                |
| Search posts             | Build                |
| Edit / Delete own posts  | Build                |
| Admin management         | Later stage          |
| S3 uploads               | Stage 2              |
| AWS RDS                  | Stage 3              |
| Docker / EC2             | Stage 4              |

## **2. Create the project on Windows**

Open PowerShell and execute these commands one by one.

```
D:
mkdir cloud-community-hub
cd cloud-community-hub

python -m venv .venv

.\.venv\Scripts\Activate.ps1

python -m pip install --upgrade pip
```

If virtual environment activation is blocked:

```
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

### **Install dependencies**

Create `requirements.txt` in the project root:

```

Flask>=3.1,<4
Flask-SQLAlchemy>=3.1,<4
Flask-Login>=0.6,<1
Flask-WTF>=1.2,<2
Flask-Migrate>=4,<5
python-dotenv>=1,<2
PyMySQL>=1.1,<2
email-validator>=2,<3
pytest>=8,<9
gunicorn>=23,<24
boto3>=1.35

```

Install:

```
pip install -r requirements.txt
```

## **3. Create the project folder structure**

Execute:

```
mkdir app
mkdir app\models
mkdir app\routes
mkdir app\templates
mkdir app\static
mkdir app\static\css
mkdir tests
```

Create the following files in VS Code.

```

cloud-community-hub/
│
├── app/
│   ├── __init__.py
│   ├── extensions.py
│   ├── models.py
│   ├── routes/
│   │   ├── __init__.py
│   │   ├── auth.py
│   │   ├── main.py
│   │   └── posts.py
│   ├── templates/
│   │   ├── base.html
│   │   ├── index.html
│   │   ├── register.html
│   │   ├── login.html
│   │   ├── dashboard.html
│   │   ├── post_form.html
│   │   └── post_detail.html
│   └── static/
│       └── css/
│           └── style.css
│
├── tests/
│   └── test_app.py
│
├── instance/
├── .env
├── .env.example
├── .gitignore
├── requirements.txt
└── run.py

```

## **4. Backend source code**

### **File 1:&#x20;**`app/extensions.py`

This file initializes Flask extensions separately, following a reusable application architecture.

```
from flask_sqlalchemy import SQLAlchemyfrom flask_login import LoginManagerfrom flask_migrate import Migratefrom flask_wtf.csrf import CSRFProtectdb = SQLAlchemy()login_manager = LoginManager()migrate = Migrate()csrf = CSRFProtect()
```

### **File 2:&#x20;**`app/models.py`

This contains our database tables.

```
    created_at = db.Column(        db.DateTime, default=lambda: datetime.now(timezone.utc)    )    is_active_account = db.Column(db.Boolean, default=True)    posts = db.relationship(        "Post", back_populates="author",        cascade="all, delete-orphan"    )    @property    def is_active(self):        return self.is_active_account    def set_password(self, password):        self.password_hash = generate_password_hash(password)    def check_password(self, password):        return check_password_hash(self.password_hash, password)class Category(db.Model):    __tablename__ = "categories"    id = db.Column(db.Integer, primary_key=True)    name = db.Column(db.String(80), unique=True, nullable=False)    posts = db.relationship("Post", back_populates="category")class Post(db.Model):    __tablename__ = "posts"    id = db.Column(db.Integer, primary_key=True)    user_id = db.Column(        db.Integer, db.ForeignKey("users.id"), nullable=False    )    category_id = db.Column(        db.Integer, db.ForeignKey("categories.id"), nullable=False    )    title = db.Column(db.String(180), nullable=False)    content = db.Column(db.Text, nullable=False)    created_at = db.Column(        db.DateTime, default=lambda: datetime.now(timezone.utc)    )    updated_at = db.Column(        db.DateTime,        default=lambda: datetime.now(timezone.utc),        onupdate=lambda: datetime.now(timezone.utc)    )    author = db.relationship("User", back_populates="posts")    category = db.relationship("Category", back_populates="posts")
```

**Database relationships:**

- One user can create multiple posts.
- Each post belongs to one user.
- Each post belongs to one category.
- Categories can contain multiple posts.

We will add `uploaded_files` and `downloads` tables when implementing the S3 module.

### **File 3:&#x20;**`app/__init__.py`

This is our Flask application factory.

```
    app.config["SQLALCHEMY_TRACK_MODIFICATIONS"] = False    if test_config:        app.config.update(test_config)    os.makedirs(app.instance_path, exist_ok=True)    db.init_app(app)    login_manager.init_app(app)    migrate.init_app(app, db)    csrf.init_app(app)    login_manager.login_view = "auth.login"    login_manager.login_message = "Please login first."    @login_manager.user_loader    def load_user(user_id):        return db.session.get(User, int(user_id))    from app.routes.auth import auth_bp    from app.routes.main import main_bp    from app.routes.posts import posts_bp    app.register_blueprint(auth_bp, url_prefix="/auth")    app.register_blueprint(main_bp)    app.register_blueprint(posts_bp, url_prefix="/posts")    @app.cli.command("seed-db")    def seed_db():        db.create_all()        categories = [            "AWS", "Azure", "DevOps", "Docker",            "Kubernetes", "Terraform", "Java",            "Python", "Linux", "Other"        ]        for name in categories:            if not Category.query.filter_by(name=name).first():                db.session.add(Category(name=name))        db.session.commit()        print("Database initialized successfully.")    return app
```

### **File 4:&#x20;**`app/routes/__init__.py`

Leave this file empty.

### **File 5:&#x20;**`app/routes/auth.py`

This handles registration, login and logout.

```
from flask import Blueprint, render_template, request, redirect, url_for, flashfrom flask_login import login_user, logout_user, current_user, login_requiredfrom app.extensions import dbfrom app.models import Userauth_bp = Blueprint("auth", __name__)@auth_bp.route("/register", methods=["GET", "POST"])def register():    if current_user.is_authenticated:        return redirect(url_for("main.index"))    if request.method == "POST":        name = request.form.get("full_name", "").strip()        email = request.form.get("email", "").strip().lower()        password = request.form.get("password", "")        confirm = request.form.get("confirm_password", "")        user_type = request.form.get("user_type", "")        skills = request.form.get("skills", "").strip()        try:            experience = int(request.form.get("experience_years", 0))        except (ValueError, TypeError):            experience = -1        if len(name) < 2:            flash("Enter a valid full name.", "danger")        elif "@" not in email or len(email) > 254:            flash("Enter a valid email.", "danger")        elif User.query.filter_by(email=email).first():
```

### **File 6:&#x20;**`app/routes/main.py`

This handles the homepage, search and dashboard.

```
from flask import Blueprint, render_template, requestfrom flask_login import login_required, current_userfrom sqlalchemy import or_from app.models import Post, Categorymain_bp = Blueprint("main", __name__)@main_bp.get("/")def index():    search = request.args.get("q", "").strip()    category_id = request.args.get("category", type=int)    query = Post.query    if search:        pattern = f"%{search}%"        query = query.filter(            or_(                Post.title.ilike(pattern),                Post.content.ilike(pattern)            )        )    if category_id:        query = query.filter_by(category_id=category_id)    posts = query.order_by(Post.created_at.desc()).all()    categories = Category.query.order_by(Category.name).all()    return render_template(        "index.html",        posts=posts,
```

### **File 7:&#x20;**`app/routes/posts.py`

This handles creating, editing, viewing and deleting technical articles.

```
from flask import Blueprint, render_template, request, redirect, url_for, flash, abortfrom flask_login import login_required, current_userfrom app.extensions import dbfrom app.models import Post, Categoryposts_bp = Blueprint("posts", __name__)@posts_bp.route("/create", methods=["GET", "POST"])@login_requireddef create():    categories = Category.query.order_by(Category.name).all()    if request.method == "POST":        title = request.form.get("title", "").strip()        content = request.form.get("content", "").strip()        category_id = request.form.get("category_id", type=int)        category = db.session.get(Category, category_id)        if not 5 <= len(title) <= 180:            flash("Title must contain 5 to 180 characters.", "danger")        elif len(content) < 20:            flash("Content must contain at least 20 characters.", "danger")        elif not category:            flash("Select a valid category.", "danger")        else:            post = Post(                title=title,
```

## **5. Frontend HTML templates**

All HTML files go inside `app/templates/`.

### **File 8:&#x20;**`app/templates/base.html`

This is the common layout for every page.

```

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">

    <title>{% block title %}Cloud Community Hub{% endblock %}</title>

    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
          rel="stylesheet">

    <link rel="stylesheet"
          href="{{ url_for('static', filename='css/style.css') }}">
</head>

<body>

<nav class="navbar navbar-expand-lg navbar-dark bg-dark">
    <div class="container">

        <a class="navbar-brand fw-bold"
           href="{{ url_for('main.index') }}">
            ☁ Cloud Community Hub
        </a>

        <div class="navbar-nav ms-auto">

            <a class="nav-link"
               href="{{ url_for('main.index') }}">Explore</a>

            {% if current_user.is_authenticated %}

                <a class="nav-link"
                   href="{{ url_for('main.dashboard') }}">Dashboard</a>

                <a class="nav-link"
                   href="{{ url_for('posts.create') }}">Publish Article</a>

                <form method="POST"
                      action="{{ url_for('auth.logout') }}"
                      class="d-inline">

                    <input type="hidden" name="csrf_token"
                           value="{{ csrf_token() }}">

                    <button class="btn btn-outline-light btn-sm">
                        Logout
                    </button>
                </form>

            {% else %}

                <a class="nav-link"
                   href="{{ url_for('auth.login') }}">Login</a>

                <a class="btn btn-info btn-sm"
                   href="{{ url_for('auth.register') }}">Register</a>

            {% endif %}

        </div>
    </div>
</nav>


<div class="container py-4">

    {% with messages = get_flashed_messages(with_categories=true) %}

        {% for category, message in messages %}

            <div class="alert alert-{{ category }}">
                {{ message }}
            </div>

        {% endfor %}

    {% endwith %}

    {% block content %}{% endblock %}

</div>


<footer class="text-center text-muted py-4">
    Cloud Community Hub | Learn. Share. Grow.
</footer>

</body>
</html>

```

### **File 9:&#x20;**`app/templates/index.html`

This is the public homepage.

```

{% extends "base.html" %}

{% block title %}Home | Cloud Community Hub{% endblock %}

{% block content %}

<div class="hero p-5 rounded mb-4 text-white">

    <h1>Welcome to Cloud Community Hub</h1>

    <p class="lead">
        Share technical knowledge, learn new technologies,
        and grow your career.
    </p>

    {% if current_user.is_authenticated %}

        <a href="{{ url_for('posts.create') }}"
           class="btn btn-light">Share Knowledge</a>

    {% else %}

        <a href="{{ url_for('auth.register') }}"
           class="btn btn-light">Join Community</a>

    {% endif %}

</div>


<form method="GET" class="row mb-4">

    <div class="col-md-7">
        <input class="form-control"
               name="q"
               value="{{ search }}"
               placeholder="Search AWS, Python, DevOps...">
    </div>

    <div class="col-md-3">

        <select name="category" class="form-select">

            <option value="">All Categories</option>

            {% for category in categories %}

                <option value="{{ category.id }}"
                    {% if selected_category == category.id %}selected{% endif %}>
                    {{ category.name }}
                </option>

            {% endfor %}

        </select>

    </div>

    <div class="col-md-2">
        <button class="btn btn-primary w-100">Search</button>
    </div>

</form>


<h2 class="mb-3">Latest Technical Articles</h2>

<div class="row">

{% for post in posts %}

    <div class="col-md-4 mb-3">

        <div class="card h-100 shadow-sm">

            <div class="card-body">

                <span class="badge bg-primary">
                    {{ post.category.name }}
                </span>

                <h5 class="mt-3">{{ post.title }}</h5>

                <p>{{ post.content[:140] }}...</p>

                <a href="{{ url_for('posts.detail', post_id=post.id) }}"
                   class="btn btn-outline-primary">
                    Read More
                </a>

            </div>

            <div class="card-footer">
                By {{ post.author.full_name }}
            </div>

        </div>

    </div>

{% else %}

    <p>No articles available yet. Be the first to publish!</p>

{% endfor %}

</div>

{% endblock %}

```

### **File 10:&#x20;**`app/templates/register.html`

```

{% extends "base.html" %}

{% block content %}

<div class="form-card mx-auto">

    <h2>Create Your Account</h2>

    <form method="POST">

        <input type="hidden" name="csrf_token"
               value="{{ csrf_token() }}">

        <label class="form-label">Full Name</label>
        <input class="form-control mb-3"
               name="full_name" required minlength="2">

        <label class="form-label">Email</label>
        <input type="email" class="form-control mb-3"
               name="email" required>

        <label class="form-label">User Type</label>

        <select class="form-select mb-3" name="user_type" required>
            <option value="student">Student</option>
            <option value="professional">IT Professional</option>
        </select>

        <label class="form-label">Skills</label>
        <input class="form-control mb-3"
               name="skills" placeholder="AWS, Python, Java">

        <label class="form-label">Experience (Years)</label>
        <input type="number" class="form-control mb-3"
               name="experience_years" min="0" max="60" value="0">

        <label class="form-label">Password</label>
        <input type="password" class="form-control mb-3"
               name="password" minlength="10" required>

        <label class="form-label">Confirm Password</label>
        <input type="password" class="form-control mb-3"
               name="confirm_password" minlength="10" required>

        <button class="btn btn-primary w-100">
            Register
        </button>

    </form>

    <p class="mt-3">
        Already registered?
        <a href="{{ url_for('auth.login') }}">Login</a>
    </p>

</div>

{% endblock %}

```

### **File 11:&#x20;**`app/templates/login.html`

```

{% extends "base.html" %}

{% block content %}

<div class="form-card mx-auto">

    <h2>Login to Community</h2>

    <form method="POST">

        <input type="hidden" name="csrf_token"
               value="{{ csrf_token() }}">

        <label class="form-label">Email</label>
        <input type="email" name="email"
               class="form-control mb-3" required>

        <label class="form-label">Password</label>
        <input type="password" name="password"
               class="form-control mb-3" required>

        <button class="btn btn-primary w-100">
            Login
        </button>

    </form>

    <p class="mt-3">
        New user?
        <a href="{{ url_for('auth.register') }}">Register</a>
    </p>

</div>

{% endblock %}

```

### **File 12:&#x20;**`app/templates/dashboard.html`

```

{% extends "base.html" %}

{% block content %}

<h2>Welcome, {{ current_user.full_name }}</h2>

<div class="row my-4">

    <div class="col-md-4">
        <div class="card p-3">
            <h5>Account Type</h5>
            <h4>{{ current_user.user_type|title }}</h4>
        </div>
    </div>

    <div class="col-md-4">
        <div class="card p-3">
            <h5>Experience</h5>
            <h4>{{ current_user.experience_years }} Years</h4>
        </div>
    </div>

    <div class="col-md-4">
        <div class="card p-3">
            <h5>My Articles</h5>
            <h4>{{ my_posts|length }}</h4>
        </div>
    </div>

</div>

<h3>My Published Articles</h3>

<a href="{{ url_for('posts.create') }}"
   class="btn btn-primary my-3">Create New Article</a>

{% for post in my_posts %}

    <div class="card p-3 mb-3">

        <h5>{{ post.title }}</h5>

        <p>{{ post.category.name }}</p>

        <a href="{{ url_for('posts.detail', post_id=post.id) }}">
            View Article
        </a>

    </div>

{% else %}

    <p>You haven't published any articles yet.</p>

{% endfor %}

{% endblock %}

```

### **File 13:&#x20;**`app/templates/post_form.html`

This template handles both create and edit.

```

{% extends "base.html" %}

{% block content %}

<div class="form-card mx-auto">

    <h2>
        {% if post %}Edit Article{% else %}Publish Article{% endif %}
    </h2>

    <form method="POST">

        <input type="hidden" name="csrf_token"
               value="{{ csrf_token() }}">

        <label class="form-label">Article Title</label>

        <input class="form-control mb-3"
               name="title"
               minlength="5"
               maxlength="180"
               value="{{ post.title if post else '' }}"
               required>

        <label class="form-label">Category</label>

        <select class="form-select mb-3"
                name="category_id" required>

            <option value="">Select Category</option>

            {% for category in categories %}

                <option value="{{ category.id }}"
                    {% if post and post.category_id == category.id %}
                    selected
                    {% endif %}>
                    {{ category.name }}
                </option>

            {% endfor %}

        </select>

        <label class="form-label">Article Content</label>

        <textarea class="form-control mb-3"
                  name="content"
                  rows="10"
                  minlength="20"
                  required>{{ post.content if post else '' }}</textarea>

        <button class="btn btn-primary">
            {% if post %}Update Article{% else %}Publish Article{% endif %}
        </button>

    </form>

</div>

{% endblock %}

```

### **File 14:&#x20;**`app/templates/post_detail.html`

```

{% extends "base.html" %}

{% block content %}

<div class="content-card mx-auto">

    <span class="badge bg-primary">
        {{ post.category.name }}
    </span>

    <h1 class="mt-3">{{ post.title }}</h1>

    <p class="text-muted">
        Published by {{ post.author.full_name }}
    </p>

    <hr>

    <div class="article-content">{{ post.content }}</div>

    {% if current_user.is_authenticated and current_user.id == post.user_id %}

        <hr>

        <a href="{{ url_for('posts.edit', post_id=post.id) }}"
           class="btn btn-outline-primary">Edit</a>

        <form method="POST"
              action="{{ url_for('posts.delete', post_id=post.id) }}"
              class="d-inline"
              onsubmit="return confirm('Delete this article?')">

            <input type="hidden" name="csrf_token"
                   value="{{ csrf_token() }}">

            <button class="btn btn-outline-danger">Delete</button>

        </form>

    {% endif %}

</div>

{% endblock %}

```

## **6. CSS styling**

### **File 15:&#x20;**`app/static/css/style.css`

```

body {
    background: #f5f7fb;
    color: #172b4d;
}

.hero {
    background: linear-gradient(120deg, #102a43, #176b87);
}

.card {
    border: none;
    border-radius: 12px;
}

.card-footer {
    background: white;
}

.form-card,
.content-card {
    max-width: 720px;
    background: white;
    padding: 30px;
    border-radius: 15px;
    box-shadow: 0 5px 25px rgba(0,0,0,0.07);
}

.content-card {
    max-width: 900px;
}

.article-content {
    white-space: pre-wrap;
    overflow-wrap: anywhere;
    line-height: 1.8;
}

.btn-primary {
    background-color: #176b87;
    border-color: #176b87;
}

.btn-primary:hover {
    background-color: #102a43;
}

footer {
    border-top: 1px solid #ddd;
}

```

## **7. Application entry point**

### **File 16:&#x20;**`run.py`

```
from app import create_appapp = create_app()if __name__ == "__main__":    app.run(        host="127.0.0.1",        port=5000,        debug=app.config["DEBUG"]    )
```

### **File 17:&#x20;**`.env`

Create this file in the project root.

```

SECRET_KEY=replace_with_a_long_random_secret
DATABASE_URL=sqlite:///cloud_community.db
FLASK_DEBUG=1

```

Generate a strong secret using:

```
python -c "import secrets; print(secrets.token_urlsafe(48))"
```

Copy the generated value into `SECRET_KEY`.

Do not commit `.env` to GitHub.

### **File 18:&#x20;**`.env.example`

```

SECRET_KEY=replace-with-your-own-secret
DATABASE_URL=sqlite:///cloud_community.db
FLASK_DEBUG=0

```

### **File 19:&#x20;**`.gitignore`

```

.venv/
__pycache__/
*.pyc
.env
.pytest_cache/
instance/
*.db
.vscode/

```

### **File 20:&#x20;**`tests/test_app.py`

We will test registration and password security.

```
import pytestfrom app import create_appfrom app.extensions import dbfrom app.models import Category, User@pytest.fixture()def client():    app = create_app({        "TESTING": True,        "SECRET_KEY": "test-secret",        "SQLALCHEMY_DATABASE_URI": "sqlite://",        "WTF_CSRF_ENABLED": False,    })    with app.app_context():        db.create_all()        db.session.add(Category(name="AWS"))        db.session.commit()        yield app.test_client()        db.session.remove()        db.drop_all()def test_homepage(client):    response = client.get("/")    assert response.status_code == 200def test_register_user(client):    response = client.post("/auth/register", data={        "full_name": "Test Student",        "email": "student@example.com",
```

## **8. Initialize the local database**

Now we are ready to run the application.

Open PowerShell from the project root.

First, activate your environment:

```
.\.venv\Scripts\Activate.ps1
```

Initialize the database:

```
flask --app run.py seed-db
```

Expected output:

```
Database initialized successfully.
```

This command creates the following tables:

- users
- categories
- posts

It also inserts the initial technology categories.

The SQLite database will be created under:

```
instance/cloud_community.db
```

## **9. Start the application**

Execute:

```
python run.py
```

Expected terminal output:

```
* Serving Flask app
* Debug mode: on
* Running on http://127.0.0.1:5000
```

Open your browser:

[Open Cloud Community Hub locally](http://127.0.0.1:5000?utm_source=chatgpt.com)

## **10. Run and test the application**

Open a second PowerShell terminal if the application is already running.

Activate virtual environment:

```
cd D:\cloud-community-hub
.\.venv\Scripts\Activate.ps1
```

Run:

```
pytest -q
```

Expected:

```
3 passed
```

### **Important folder correction**

The commands in Section 3 should create `app\routes` but should not create `app\models`.

We are using a single `app/models.py` file, not a `models` directory. If you created the empty `app\models` directory, remove it:

```
Remove-Item .\app\models -Recurse -Force
```

Your final structure should have `app\models.py` and `app\routes\`.

## **11. Test the application in your browser**

**Local application testing**

1

**Homepage**

[AI-Driven DevOps: Building & Deploying with Kiro CLI | by Fawaz C P | Jan, 2026 | Medium](https://images.openai.com/static-rsc-4/2aa-cqEBA_tDmtoDlCe35koQ4IWeip-ADy_1DWZELaOxahYfKqtXpqwwn4xpSINc1qr5lCYDopU7zDkhLjSUoui6QHfkcmqencqPmouq09K0u9ALEitgdnbK1fWAnhP0_Zma47X3nRsHgVrLPcVd7N8OBMz0fy3e3K4mN6Oy6-8?purpose=inline)

[medium.com](https://medium.com/%40fawazcp/ai-driven-devops-building-deploying-with-kiro-cli-533c763d391a?utm_source=chatgpt.com)

Browse technical articles and search categories.

2

**Registration**

[Placify | Devpost](https://images.openai.com/static-rsc-4/qOBD0Nf-5k3PxFKpbdkpIc1CLjj7yb6t9Mrx6GnppiOjeTQ8HT02w1FJR2-V5cy6bfTJB69i4gR2R8R--QTv3H5kwBDxv_nODOc5Iu0sB5OSRzFHLTdFdAwLnTmEMKFq4GHjjJBwTBQEpAB7bL-v7nImL4iaOLr5CktA07r3MU8?purpose=inline)

[devpost.com](https://devpost.com/software/placify?utm_source=chatgpt.com)

Register as a student or IT professional.

3

**Dashboard**

[Customer Experiences | Ifabula](https://images.openai.com/static-rsc-4/RnjKehVSm9N4ockYB-_a8-giImxKUpbJ-yDsMqRIFLxdWV8ttvN1YwKBtIMnhGwiSsenFIf2V8Og4YBbffSdRUuxnDBdTe_LA_Z8ZfoaE0UT-zzh3GdPM4bPAPakyq2rqMMoGMm3ZLujV4i3Wfd9BeDEs_HnoCFbuUD4pTszRdc?purpose=inline)

[ifabula.com](https://ifabula.com/services/customer-experiences?utm_source=chatgpt.com)

View account details and your published articles.

Use this testing sequence:

| Test                | Expected result          |
| ------------------- | ------------------------ |
| Open homepage       | Homepage loads           |
| Register new user   | Account created          |
| Register same email | Duplicate rejected       |
| Login               | Login successful         |
| Wrong password      | Login rejected           |
| Create article      | Article published        |
| Search AWS article  | Matching article appears |
| Edit own article    | Article updated          |
| Delete own article  | Article deleted          |
| Logout              | Session terminated       |

These are UI reference images, not screenshots of your running application.

## **12. GitHub integration**

Once local tests pass, create a GitHub repository named:

`cloud-community-hub`

Then execute:

```
git init

git add .

git commit -m "Initial Cloud Community Hub Flask application"

git branch -M main

git remote add origin https://github.com/YOUR_USERNAME/cloud-community-hub.git

git push -u origin main
```

Verify that `.env` is not included:

```
git status
```

Never push database passwords, AWS access keys, or secret values.

## **13. What comes next: Our AWS and DevOps roadmap**

1. Current stage

   **Stage 1 – Flask application**

   Registration, authentication, dashboard, posts, categories and local database.
2. **Stage 2 – AWS S3 integration**

   Upload PDF, DOCX, PPTX and ZIP files. Store files in a private S3 bucket.
3. **Stage 3 – AWS RDS MySQL**

   Migrate the application database from SQLite to AWS RDS.
4. **Stage 4 – Docker and EC2**

   Containerize the application and deploy it on Amazon EC2.
5. **Stage 5 – Terraform**

   Create reusable Terraform modules for VPC, IAM, EC2, RDS and S3.
6. **Stage 6 – CI/CD**

   GitHub Actions pipeline with testing, Docker image building, scanning and deployment.
7. **Stage 7 – Monitoring and security**

   CloudWatch, IAM hardening, alarms, backup and recovery.

## **14. Your first implementation milestone**

Please complete these three activities before we move forward:

**Stage 1 completion checklist**

Python virtual environment and dependencies installed.

Database initialized successfully.

Application running and tests passing.

**If you encounter an error, paste it below.**

Submit implementation progress

**One important rule for this project:** We will not proceed to AWS deployment until the local application works correctly. This will make troubleshooting much easier and help us build a proper DevOps workflow rather than simply deploying code that has not been tested.
