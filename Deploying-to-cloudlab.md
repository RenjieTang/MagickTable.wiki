> :exclamation: Assumes you have an account on cloudlab.us

## Steps

- Create an experiment
Accept the default parameters

- install packages

`sudo apt-get install apache2 python3 python3-pip libapache2-mod-wsgi-py3`

`sudo pip3 install django virtualenv`

- clone code 
`git clone https://github.com/RenjieTang/MagickTable.git`

> :exclamation: Change path in html to public address of the box

> :exclamation: Check the path in ```tiler/views.py```

- Switch to ```webservice``` branch and activate virtualenv
`git checkout webservice'
`source magickTableEnv/bin/activate` or
`virtualenv --python=python3 magickTableEnv`

- install django
`pip3 install django pil`

- copy apache conf to ```/etc/apache2/sites-available/```

> :exclamation: Check paths in the conf file

- restart apache2 ```sudo service apache2 restart```



