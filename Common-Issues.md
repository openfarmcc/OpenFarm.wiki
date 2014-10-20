**Note:** If you run across any issues getting OpenFarm up and running and solve them _please_ help others by taking a minute to add your instructions, workaround, StackOverflow links, etc here.

***

##Gem/Bundle Issues
* **An error occurred while installing libv8 (3.16.14.3), and Bundler cannot continue.**
  * If you are running OSX Mavericks or Yosemite (10.9 or 10.10) `therubyracer` gem can have trouble installing its dependency `libv8`. ~~Explicitly building this version of the libv8 gem can help, as explained on [this StackOverflow post](http://stackoverflow.com/questions/24081473/how-to-install-therubyracer-gem-on-10-10-yosemite).~~ Try running `bundle update libv8` before running `bundle install`.
