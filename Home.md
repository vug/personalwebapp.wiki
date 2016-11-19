# Repository
- Clone repository `git clone https://github.com/vug/personalwebapp.git`

# Virtual environment

## Anaconda

- Create a new virtual `conda create --name personalwebapp python=3.5`
- Activate environment. Windows: `activate personalwebapp`, OSX: `source activate personalwebapp`
- Deactive environment. Windows: `deactivate personalwebapp`, OSX: `source deactivate personalwebapp`

## Ubuntu

There is no Python 3.5 in `apt-get`. Download source code of release, for example [Python Release Python 3\.5\.2 \| Python\.org](https://www.python.org/ftp/python/3.5.2/Python-3.5.2.tgz), from https://www.python.org/downloads/

First install the sqlite dependencies `sudo apt-get install libsqlite3-dev`

```
cd ~
wget https://www.python.org/ftp/python/3.5.2/Python-3.5.2.tgz
tar -zvxf Python-3.5.2.tgz
mkdir python35
cd Python-3.5.2/
./configure --prefix=$HOME/python35 --enable-loadable-sqlite-extensions
make
make install
```
Now we have a working Python 3.5 executable at `~/python35/bin/python`. Use that to create a new virtual environment. `mkvirtualenv personalwebapp -p ~/python35/bin/python3`.

# Dependencies

## Production

- mikasa dependencies
  - On Windows install [Microsoft Visual C++ Build Tools](http://landinghub.visualstudio.com/visual-cpp-build-tools) 
  - On Unix install `sudo apt-get install -y libffi-dev libssl-dev`
- `pip install -r requirements.txt`

## Development

### SQLite from command-line

Install [sqlite3](https://www.sqlite.org/cli.html) `sudo apt-get install sqlite3`
Connect to local sqlite database file `sqlite3 app.db`

Some commands

```
SELECT * from sqlite_master;
SELECT name FROM sqlite_master WHERE type='table';
SELECT * FROM user;
.exit
```

# Initialization

Create `secret_key` for Flask-Login security features, create SQLite database, create at least one user to be able to write blog posts.

```
python manage.py gen_secret
python manage.py create_db
python manage.py create_user --email johndoe@mail.com --password pass --fullname "John Doe"
```

# Unit Tests

At the project root directory, run `python -m unittest tests` or `python -m unittest --verbose tests`


# Run Application

- `python runserver.py`  runs in default port 8000
- `python runserver.py --port 8888`  to set the port number
- `gunicorn wsgi:app`  runs the app via gunicorn webserver
- `gunicorn -b :5000 wsgi:app`  set the port in gunicorn

# Supervisor

## Configuration

Supervisor configuration file `sudo vim /etc/supervisor/conf.d/personalwebapp.conf`

```
command = /home/ubuntu/.virtualenvs/personalwebapp/bin/gunicorn wsgi:app -w 3
directory = /home/ubuntu/personalwebapp
user = ubuntu
stdout_logfile = /home/ubuntu/personalwebapp/logs/gunicorn/gunicorn_stdout.log
stderr_logfile = /home/ubuntu/personalwebapp/logs/gunicorn/gunicorn_stderr.log
redirect_stderr = True
```

## Usage
Supervisor commands

```
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl start personalwebapp
sudo supervisorctl stop personalwebapp
sudo supervisorctl restart personalwebapp
```

# Misc

## SSH to EC2

create `~/.ssh/config` file on development machine to establish ssh connections easier.

```
Host mywebserver
    HostName IP_OF_EC2_INSTANCE
    User ubuntu # or ec2-user depending on the choice of AMI
    IdentityFile ~/.ssh/PRIVATE_KEY_FILE.pem
```

# Blog

 - Blog: Flask and markdown based blogging system
 - [Using the markdown language | Flask (A Python Microframework)](http://flask.pocoo.org/snippets/19/)
 - [Python Markdown](http://pythonhosted.org/Markdown/)

# Layout

## TODO

- Hidden blog post editor page where I can type markdown code of the selected post
- Put a border-bottom to the selected page's navigation button
 - darker color than the hover one
 - don't touch the flex grow size
- Subpages have a main template where main links are shown at the bottom with tiny icons. Non distractive interface
- So, I need two base templates. 
 1. One that includes all Javascript and CSS
 1. Another for subpages
- Try [wireframe](https://wireframe.cc/) designing
- Use good typography. Choose matching google fonts
- import palette to generate random color palettes
- How to do the navigation in content pages? For example music has to be split into Sakareller, Personal and Axel & Rey
 - Use tabs
 - Replace the top navigation bar with content page's subpages
 - When clicked/hovered show a dropdown menu

## Done
- Inspired by [this personal page](http://www.jamesharding.ca/).
- Have a simple homepage with links to
 - About: introduction, downloadable resume
 - Music: Sakareller and my personal music projects
 - Projects: Everything I made!
 - Blog: where I share ideas
 - Contact: social media accounts
- Don't use bootstrap. Do the layout using CSS flexbox.
 - [Using CSS flexible boxes - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Flexible_Box_Layout/Using_CSS_flexible_boxes)
 - [Holy Grail Layout — Solved by Flexbox — Cleaner, hack-free CSS](https://philipwalton.github.io/solved-by-flexbox/demos/holy-grail/)
 - [Modern web layout with flexbox | Webdesigner Depot](http://www.webdesignerdepot.com/2015/09/modern-web-layout-with-flexbox/)
 - [Solved by Flexbox — Cleaner, hack-free CSS](https://philipwalton.github.io/solved-by-flexbox/)
 - [Mastering CSS Layout with Flexbox](http://www.sketchingwithcss.com/samplechapter/)
 - [Laying Out A Flexible Future For Web Design With Flexbox – Smashing Magazine](https://www.smashingmagazine.com/2015/08/flexible-future-for-web-design-with-flexbox/)
 - [Flexbox Layouts](https://davidwalsh.name/flexbox-layouts)
 - [A Complete Guide to Flexbox | CSS-Tricks](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
 - [The web designer's guide to flexbox | Creative Bloq](http://www.creativebloq.com/web-design/solve-layout-problems-flexbox-21619093)
- Use a [subtle pattern](http://subtlepatterns.com/) such as "[handmade paper](http://subtlepatterns.com/handmade-paper/)"
- Use normalizer
