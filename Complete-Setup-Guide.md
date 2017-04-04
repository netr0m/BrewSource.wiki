## Getting started, everything you need.
### For Sails // Frontend
- You will need [NodeJS](https://nodejs.org/en/) and [SailsJS](http://sailsjs.com/get-started) in order to run the Sails-driven part of the application on your machine.

- After you've cloned the repository, checkout to the sails branch by typing
``
git checkout sails
``
- Now, while in the terminal, navigate to your local clone (folder) and type
``
npm install
``
- **Finally, run sails lift in the command line**

### For Python // Backend
- You will need [Python 3.x.x](https://www.python.org/downloads/) for the Raspberry Pi in order to get the temperature-monitoring going.
- You will also need the [DS18B20 Waterproof Digital Temperature Sensor](https://www.adafruit.com/product/381) to read temperatures
- **The launcher.sh script is used to run the python script on reboot**
- _In order to get this working, you'll need to run:_
<br>``
sudo crontab -e
@reboot sh /home/pi/brewpi/launcher.sh >/home/pi/logs/cronlog 2>&1
``

- **The Python script is dependent on a package called MySQLdb**

- _To install this on your Pi, you'll need to run_
``
sudo apt-get install python-mysqldb
``
- In the file _thermometer.py_, fill in connection info for your own database in the following line:
<br>``
db = MySQLdb.connect("host","username","password","database")
`` 
- Using the command line, navigate to the directory containing your local clone (folder)
- **Finally, type python thermometer.py**