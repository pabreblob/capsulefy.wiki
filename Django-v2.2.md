Django has recently(April 1st) updated to version 2.2. According to the releases notes:

"To catch usage mistakes, the test Client and django.utils.http.urlencode() now raise TypeError if None is passed as a value to encode because None can’t be encoded in GET and POST data. Either pass an empty string or omit the value."

Src: https://docs.djangoproject.com/en/2.2/releases/2.2/#miscellaneous

Now, some tests will fail because our values in files are "None".

We recommend to solve this problem in your tests and, more important, update your Django version in your local computer to have the same version we are using in Travis.