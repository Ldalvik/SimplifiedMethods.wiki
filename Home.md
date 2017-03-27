# Welcome to the SimplifiedMethods wiki!

This will be the "how to" area of SimplifiedMethods. I will list how to use every method I put in this project.

Remember that if you move the code for the methods into the file you are using the methods in, you can take away the file name at the beginning of each method, e.g.
calling from another file

       makeToast.makeToastLong(
in file
       makeToastLong(

## Make Toast Long/Short

     public void YourMethod(View v){
         makeToast.makeToastLong(this, "Your text")
     }
To make a short toast, simply replace
     makeToastLong
with
     makeToastShort
## Go to external URL

      public void YourMethod(View v){
          goToUrl.goToUrl(this, "google.com");
     }
(no "https://" needed, it is supplied in the method.)

## Open dialog

      public void YourMethod(View v){
           openDialog.
