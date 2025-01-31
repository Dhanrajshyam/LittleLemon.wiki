```markdown
# 📂 Project Structure

Here is an overview of the **Little Lemon** Django app structure.

LittleLemon/ 
> │-- manage.py # Main Django management script 
> │-- Littlelemon/ # Core Django app
> >   │-- settings.py # Configuration 
> >   │-- urls.py # Routes for whole project

> │-- Restaurant/ # Restaurant module/app
> >   │-- views.py # Views 
> >   │-- urls.py # Routes for Restaurant module
> >   │-- models.py # Models
> >   |-- static # Static files for the app
> > >     |-- css # Contains stylesheets for the app`
> > >     |-- img # Contains image files for the app`

> │-- templates/ # HTML templates 
> >   |-- index.html # Homepage for restaurant

> │-- requirements.txt/ # Project dependencies