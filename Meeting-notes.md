:date: 01/19/2018

### Status

Renji has an implementaion based on python 3.5 and imagemagick :link: https://github.com/RenjieTang/MagickTable
. This works for small tables but crashes for tables of >=300 rows with 10 attributes

### Things to look at

- Start tiling the image during rendering itself. This is as opposed to creating a large image on the server and then tiling when sending to client.
- Truncate text columns to less number of characters
- Work with really small character sizes to reduce the size of the image
- Try lower resolution

