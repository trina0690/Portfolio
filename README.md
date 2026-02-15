# Debamala Das Adhikari - Portfolio Website

A professional Django-based portfolio website showcasing data analytics projects and experience.

## Features

- **Professional Navy & Gold Design**: Elegant, corporate color scheme
- **Responsive Layout**: Works perfectly on desktop, tablet, and mobile
- **STAR Format Projects**: All projects presented using the STAR (Situation, Task, Action, Results) method
- **Dynamic Content**: Easy to update through Django views
- **SEO Optimized**: Clean semantic HTML structure
- **Fast Loading**: Optimized CSS with no external dependencies except fonts

## Project Structure

```
portfolio_project/
├── portfolio_site/          # Django project settings
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
├── portfolio/               # Main app
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── views.py
│   └── urls.py
├── templates/               # HTML templates
│   └── home.html
├── static/                  # Static files
│   └── css/
│       └── style.css
├── manage.py
└── requirements.txt
```

## Local Setup

### Prerequisites
- Python 3.8 or higher
- pip (Python package manager)

### Installation Steps

1. **Clone or download the project**
   ```bash
   cd portfolio_project
   ```

2. **Create a virtual environment**
   ```bash
   python3 -m venv venv
   ```

3. **Activate the virtual environment**
   - On macOS/Linux:
     ```bash
     source venv/bin/activate
     ```
   - On Windows:
     ```bash
     venv\Scripts\activate
     ```

4. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

5. **Run migrations** (creates database)
   ```bash
   python manage.py migrate
   ```

6. **Create a superuser** (optional, for admin access)
   ```bash
   python manage.py createsuperuser
   ```

7. **Run the development server**
   ```bash
   python manage.py runserver
   ```

8. **View the website**
   Open your browser and go to: `http://127.0.0.1:8000/`

## Deployment Options

### Option 1: PythonAnywhere (Free)

1. Sign up at [pythonanywhere.com](https://www.pythonanywhere.com)
2. Upload your project files
3. Set up a web app using Django
4. Configure static files path: `/static/` → `/home/yourusername/portfolio_project/static`
5. Reload the web app

**Free tier includes:**
- yourusername.pythonanywhere.com URL
- Sufficient for portfolio sites

### Option 2: Heroku (Free Tier Available)

1. Install Heroku CLI
2. Create `Procfile`:
   ```
   web: gunicorn portfolio_site.wsgi
   ```
3. Add `gunicorn` to requirements.txt
4. Deploy:
   ```bash
   heroku login
   heroku create your-portfolio-name
   git push heroku main
   ```

### Option 3: Railway.app (Free Tier)

1. Sign up at [railway.app](https://railway.app)
2. Connect your GitHub repository
3. Railway auto-detects Django
4. Set environment variables
5. Deploy with one click

### Option 4: Vercel (Free)

1. Install Vercel CLI: `npm i -g vercel`
2. Create `vercel.json`:
   ```json
   {
     "builds": [
       {
         "src": "portfolio_site/wsgi.py",
         "use": "@vercel/python"
       }
     ],
     "routes": [
       {
         "src": "/(.*)",
         "dest": "portfolio_site/wsgi.py"
       }
     ]
   }
   ```
3. Run: `vercel`

### Option 5: DigitalOcean App Platform ($5/month)

1. Create account at [digitalocean.com](https://www.digitalocean.com)
2. Connect GitHub repo
3. Configure as Python app
4. Auto-deploy on push

## Customization

### Update Content

Edit `/portfolio/views.py` to change:
- Personal information
- Projects details
- Skills
- Experience
- Education

### Change Colors

Edit `/static/css/style.css` and modify CSS variables at the top:
```css
:root {
    --navy-900: #0a1628;
    --gold-400: #d4af37;
    /* etc. */
}
```

### Add New Sections

1. Add new section in `templates/home.html`
2. Pass data from `views.py`
3. Style in `static/css/style.css`

## Production Checklist

Before deploying to production:

1. **Security Settings** - In `settings.py`:
   ```python
   DEBUG = False
   SECRET_KEY = 'generate-new-secret-key'
   ALLOWED_HOSTS = ['yourdomain.com', 'www.yourdomain.com']
   ```

2. **Static Files**:
   ```bash
   python manage.py collectstatic
   ```

3. **Environment Variables**: Use `.env` file for sensitive data

4. **Database**: Consider PostgreSQL for production instead of SQLite

## Custom Domain

After deployment, you can connect a custom domain:

1. Purchase domain (Namecheap, Google Domains, etc.)
2. Configure DNS settings in your domain registrar:
   - Add A record pointing to your server IP
   - Or CNAME pointing to your hosting platform
3. Update `ALLOWED_HOSTS` in settings.py

## Tech Stack

- **Backend**: Django 5.0.1
- **Frontend**: HTML5, CSS3 (No JavaScript required)
- **Fonts**: Google Fonts (Playfair Display, IBM Plex Mono, Work Sans)
- **Hosting**: Platform-agnostic (works on any Django-compatible host)

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance

- ✅ No JavaScript dependencies (faster loading)
- ✅ Optimized CSS (single file, ~30KB)
- ✅ Google Fonts preloaded
- ✅ Semantic HTML for SEO
- ✅ Responsive images support

## Support & Maintenance

### Updating Content
Simply edit `views.py` and restart the server. No database changes needed for content updates.

### Adding Blog/Dynamic Content
If you want a blog or CMS features later, you can:
1. Create Django models in `models.py`
2. Set up admin interface
3. Migrate database
4. Update templates

## License

Personal portfolio project - feel free to use as template for your own portfolio.

## Contact

Debamala Das Adhikari
- Email: debamaladasadhikari@gmail.com
- LinkedIn: [linkedin.com/in/debamala-das-adhikari-085a8730a](https://linkedin.com/in/debamala-das-adhikari-085a8730a)

---

**Built with Django & Professional Design Principles**
