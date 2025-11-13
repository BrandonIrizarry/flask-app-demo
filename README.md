# Introduction

Demo of a simple Flask app, after <https://github.com/tonyflo/flask-app-demo>.

The difference here is to conserve, mainly for my own future
reference, pointers for how to integrate the app as a feature of my
website. This for now means making the app accessible via clicking a
link.

There were various tricky pitfalls along the way:

1. Making sure `/home/bci` on the server has 775 permissions.
2. Matching `location /app/` with mentions of `app` in the Flask routes themselves.
3. Making sure SSL wasn't getting in the way somehow.
4. Getting used to restarting `nginx` every time the website config is
   modified.
5. Various miscellaneous wranglings with using Tramp and `sudo-edit`
   inside Emacs (which, to be fair, still made things *way* easier for
   me.)
6. Compiling together this fork, along with this README document. This
   included adding another SSH key to my GitHub profile so I can push
   directly from the server.
7. Going through a little bit of `systemd` learning curve.
8. Making sure `bci` belongs to the correct users group (in this case,
   `www-data`, not to mention `sudo`).
9. Upgrading the server instance to Trixie (it's Debian.)

At one point, I even reinstalled my website's server instance, just to
make sure I hadn't caused irrevocable damage on my first attempt.

Shoutout to @tonyflo for a [well-made
tutorial](https://www.youtube.com/watch?v=KWIIPKbdxD0). In particular,
this does a good job condensing a very complicated subject into
sensible, actionable steps.


## Systemd service unit: `flask-app-demo.service`

```
[Unit]
Description=Gunicorn instance to serve Peak Flask app
After=network.target

[Service]
User=bci
Group=www-data
WorkingDirectory=/home/bci/flask-app-demo
Environment="PATH=/home/bci/env/teton/bin"
ExecStart=/home/bci/env/teton/bin/gunicorn --workers 3 --bind unix:peak.sock -m 007 wsgi:app

[Install]
WantedBy=multi-user.target
```

## Nginx Configuration Snippet (for the `sites-available` configuration)

This snippet can go right underneath your conventional`location /`
block.

```
location /app/ {
    proxy_pass http://unix:/home/bci/flask-app-demo/peak.sock ;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

## Website Homepage

Nothing really to see here, other than a link to the Flask app.

My idea is to host my apps in a kind of gallery on my website. This
repo is, at its core, a basic proof-of-concept for that, which is
meant to be expanded.

```html
<!DOCTYPE html>
<h1>My website!</h1>
<p>This is my website. Thanks for stopping by!</p>
<p>Now my website is live!</p>

<a href="/app">Goto App</a> 
```



