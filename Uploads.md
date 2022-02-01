The Upload Portal currently works from this page with no login


[https://agclimatebr.leeds.ac.uk/upload](https://agclimatebr.leeds.ac.uk/upload)


# Upload file type

The upload box will only take image files with tiff or png file extensions. In order to guarantee
the files fit to the map, they should be reprojected to web (google) mercator: EPSG:3857 or EPSG:4326.
Newer upload files should overwrite older ones in the website.

**please use the following file name convention:**

- <index_name>_YYYY_MM.tif (where <index_name> can take: IIS3, RZSM, SPI01, SPI03, SPI06 and SPI12)

# Allowed Users

To keep track of things, each user is allocated a space for their uploads, before they are backed
up on the university storage, and incorporated into the website. Additionally uploads and users
are logged into a file. This allows some degree of traceback should something go wrong.


# Adding a new permissable user

We can add a new permissable user and upload code by navitgating to the AgroClim directory
and running the following code:

`python -m app.serverscripts.new_user UserName SecretCodeToEnter`

If a password has already been used you will get an error containing ‘UNIQUE constraint failed’
error message.


## New Upload Database

In the case where we want to delete the existing database and create a new one, we can use the
following script:

`python -m app.serverscripts.secure_db --wipe`