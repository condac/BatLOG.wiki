Welcome to the BatLOG wiki!

# Quick guide
This app is made to keep track of how much you have used your battery. All data is saved to your external storage in your phone so you can easy make backups of the data. Look for the BatLog folder in the same folder as the DCIM folder is located.  This is important because your phone will not survive long compared to how long you want your records of your battery history. 

All logged data is saved as csv files and json files for configurations. So you can open the csv file in your favorite spreadsheet program and do plots and statistics 

## Add battery
When you start the app the first time it is empty. To add a new battery click the + sign in the lower right corner. 
You have a few fields you can fill in here. Fields with a Star * is mandatory fields. All fields can be changed afterwards **except the ID**. 
* **ID** * id number used internal to the program, but also useful as a uniqe number for your battery. Default value here is the first free value. You can enter any number as long as it is not already used. 
* **Name** * This is the name the battery will show up as in your app. Use something that is easy for you to identify what battery it is. Ex "the Red radio battery" or if you have alot of identical battery you can name it "car battery 13". Just remember to write the ID or this name on the battery so you can find what is what when you have forgotten. 
* **Group** * A battery is placed in a group so you can sort your batteries in the main screen to find them faster. You can create a new group in the group menu. 
* **Manufacturer** Info for you to identify battery easier. Not used for anything but presentation. In the future sorting by this field might be implemented. 
* **Model** Info for you to identify battery easier. Not used for anything but presentation. In the future sorting by this field might be implemented. 
* **mAh** This should be the mAh printed on the label of your battery. Used for presentation and calculations for total life and est cycles etc...
* **Volt** This should be the nominal voltage printed on the label of your battery. Used for presentation and calculations for total life and est cycles etc...
* **Date** Information when you bought the battery. Might be used in the future for calculations. 

## Add a charge cycle
When you have charged your battery you should add a charge cycle to your battery. Click the +1 button for your battery in the battery list. Then click the "ADD CYCLE" button. Depending on what you have done and what the charger can tell you there are a few fields with data you can enter. 

### I have just charged the battery my charger told me nothing
You have 2 options here. just click the ok and leave all fields empty. Or guess how much you have charged and enter it in the charged field. If you have run your battery empty and charged it full you can enter the mAh printed on the label of your battery. if you think that you have just charged half the battery enter half of the value. This data is used to estimate the total usage off the battery so guessing values can still be useful. 

### I have charged the battery full or partially and the charger told me the mAh charged
Enter the value the charger told you in the Charged field and click OK. 

If your charger told you your internal resistance of the battery you can also enter it every time if you want. This function is very rare on chargers so your might not have it. 

### I have done a storage charge. 
Here you have 2 scenarios. 

* **Scenario 1**: The battery was already charged over the storage level and the charger discharged the battery to bring it down to storage. In this case you do nothing. The battery was just used and have not made a charge cycle. Next time you use the battery and charge it you add that as the charge cycle. ~~(coming soon) In this case just check the storage checkbox and click OK.~~

* **Scenario 2**: The battery was used and the charger had to charge the battery to bring it up to storage level. Enter the mAh the storage charge put in the battery in the charged field and click OK. 

### I have made a full charge and I forgot the mAh value or the charger reset and I didn't have time to read it
Do not worry. If you add a cycle and don't add any to the fields it will use an average value of the times you have entered a value when doing calculations. So if you add 100 cycles with no data and then add 1 cycle with data it will use that data on all the other 100 times also. 

So if you have an old battery you can add one cycle and enter mAh value that represent the average how you have used the battery on the previous 100 cycles, then go to edit battery and change cycles to 100 and it will take that value and average it over the 100 cycles. And when you add more values the average value will get better for the 100 cycles with no values. 

### The Total capacity field
This field is used to log the health of your battery. Here you should enter the total capacity the battery have left when used from full charge to empty. This value is used to calculate Life left in battery compared to what is stated on the marking on the battery. At the moment only the last entered value is used for calculations, But all values you enter over time is saved so you can plot this value with your computer if you open the csv files. And in the future the app might have some own functions for this. 

Best way to calculate this field is to charge the battery full and then do a discharge in your charger to measure the total mAh capacity. Do this in a controlled way so when you do this the next time you do it the same way. 

You can also use the battery until it is empty and then charge it full and enter that value. But this have some issues. When charging a battery some of the energy the charger put in the battery escape as heat and the older the battery gets the more heat it will produce but the charger can't tell if the mAh it calculates was used in the charge turned into heat or was stored in the battery. 