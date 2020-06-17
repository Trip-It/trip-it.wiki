# Development cycle III
##

## OBD Data Evaluation

For evaluation of the real data of the car, a Bluetooth OBD(OnBoardDiagnostics) is used to retrieve the real data. Therefore, the mobile application is connecting to the OBD via Bluetooth and reading its services and characteristics. For evaluation the data needs to be interpreted and "translated" into useful data. Furthermore, the data will be saved in a database in intervals. Then, the data of the car model can be compared to the real data and eventually evaluated by reverse engineering. The overall structure of the program is given as follows:
1. Communication Screen(Screens)
2. Data Screen (Screens)
3. Communication Manager (Services)
4. OBD Database (Services)
5. OBD Data Interpreter (Services)

### Communication Screen
The Communication Screen is established in order to connect and disconnect to the OBD by searching for him and typing on the button "connect"
### Data Screen
The Data Screen is displaying the services and characteristics of the OBD. Primarily, it is only there for testing purposes. Eventually, if time is sufficient, it will eventually be enhanced for proper data viewing
The Data Screen is displaying the 
### Communication Manager
The Communication Manager is a class that is using the FlutterBlue-library to connect and disconnect the mobile phone with the OBD. Also, it reads the services and characteristics.
### OBD Database
The OBD Database is there for saving the real data from the Data in order to evaluate them afterwards.
### OBD Data Interpreter
The Data Interpreter is interpreting the read data as it is only given as binary/hexadecimal data. Therefore, the protocols of the cars need to be interpreted and "translated". This is a complex part, as every car is having a different protocol. The data is received encoded and needs to be decoded into the car state, which is containing a time stamp, speed, state of charge and state of health. It can be adapted individually. **Unfortunately, the translation itself is not yet implemented. **
##Protocol
The crucial part of translation of the raw data into usable data are the car protocols. Every car has a different protocol in order to translate the raw data. The protocols need to be added in the Programm. Therefore, the OBD Data Interpreter is filtering the incoming data according to the Bluetooth SIDs of the to be translated data. The protocols include the SIDs as well as the translation. According to the used car, the OBD Data Translator is SIDs given in the according car protocol. Then, it translated the data. In order to add another car protocol, it simply needs to be included in the Programm equal to the already given Renault ZOE protocol.

###Problems to be solved in order to create a useful application
1) Find OBD that works with FLUTTER BLUE
2) Eventually solve OBD hardware connection problems
3) Finish programming of OBD Data Translator (include how to translate EV raw data into useful data eg. speed, SOH, SOC.)
4) Add more protocols of EVs (SIDs, translation parameters)

###Useful sources 
[CANZE RENAULT ZOE EVALUATION](https://canze.fisch.lu/)
[EV Notify Application](https://github.com/EVNotify/EVNotify)