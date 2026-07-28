# Portfolio Site

A minimal two-page personal website built with Django, demonstrating the MVT (Model-View-Template) architecture.

## Pages
- Home (`/`) — displays student name and tagline
- Education (`/education/`) — displays school name and graduation year

## How to Run

1. Clone the repository:
git clone https://github.com/Autrine/portfolio_site.git 
cd portfolio_site

2. Create and activate a virtual environment:
python -m venv venv
source venv/bin/activate   # Mac/Linux
venv\Scripts\activate      # Windows

3. Install Django:
pip install django

4. Run the development server:
python manage.py runserver

5. Open your browser and visit:
http://127.0.0.1:8000/