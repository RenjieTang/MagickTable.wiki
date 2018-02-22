> :exclamation: Assumes you have an account on cloudlab.us

## Steps

- Create an experiment
Accept the default parameters

- install packages

`sudo apt-get install apache2 python3 python3-pip libapache2-mod-wsgi-py3`

`sudo pip3 install django virtualenv`

- clone code 
`https://github.com/RenjieTang/MagickTable.git`

- Switch to ```webservice``` branch and activate virtualenv
`source magickTableEnv/bin/activate`

- install django
`pip3 install django pil`

- copy apache conf to ```/etc/apache2/sites-available/```

- restart apache2 ```sudo service apache2 restart```

