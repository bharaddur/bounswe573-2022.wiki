In order to run this app in local environment, app itself needs to be cloned from the public repo.

Public Repo HTTP: https://github.com/bharaddur/bounswe573-2022.git

From terminal, below commands needs to be given:

$ git clone https://github.com/bharaddur/bounswe573-2022.git

After cloning is done

$ docker-compose build

It may take a while for it to compose the dockerized application but when it is done it will be ready to be
used. There is no additional command needed as “python manage.py runserver” and “python manage.py
migrate” is done in entrypoint script.