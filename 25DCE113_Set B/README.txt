SET B – RESTAURANT BILLING COUNTERS

Folder structure:
src/
  kitchen/
    model/
      Menu.java
      ItemUnavailableException.java
      DaySales.java
      Counter.java
      DineInCounter.java
      OnlineCounter.java
    app/
      Main.java

Compile from the folder containing src:
    javac -d out src/kitchen/model/*.java src/kitchen/app/Main.java

Run:
    java -cp out kitchen.app.Main

Note:
Bill-line order can change because both counters run concurrently.
The final summary should always be:
Dine-in: 3 bill(s), 1 rejected, Rs. 760
Online: 3 bill(s), 1 rejected, Rs. 820
Total bills: 6
Rejected: 2
Day total: Rs. 1580
