# example
A very basic example for using the options. It's basically a "Hello World"-application that allows you to give a name and a greet on the command line. The default for the name is "World" by default, but may be defined using the option --name <NAME>, or -n <NAME> for short. The default for the greet is "Hello" by default, but may be defined using the option --greet <GREET>, or -g <GREET> for short. Additionally, you may optionally change the number of times "<GREET> <NAME>!" is printed using the option --repeat (or -r for short).

'''
int
main(int argc, char *argv[]) {
    ReturnCodes ret = STAT_OK;
    // print how to get the help screen
    try {
        // parse options
        if(!getOptions(argc, argv)) {
            throw std::runtime_error("Please check your options.");
        }
        // check for additional (meta) options
        if(myOptions.getBool("help")) {
            // print the help screen
            printAppVersion();
            printCopyrightAndContact();
            myOptions.printHelp(std::cout);
        } else if(myOptions.getBool("version")) {
            // print version
            printAppVersion();
        } else {
            // do something
            std::string name = myOptions.getString("name");
            std::string greet = myOptions.getString("greet");
            int number = 1;
            if(myOptions.isSet("repeat")) {
                number = myOptions.getInteger("repeat");
            }
            for (int i=0; i<number; ++i) {
                std::cout << greet << " " << name << "!" << std::endl;
            }
        }
    } catch(std::runtime_error &e) {
        cerr << e.what() << endl;
        ret = STAT_READ_COMMENT;
    }
    if(ret!=STAT_OK) {
        cerr << "Quitting (on error)." << endl;
    }
    return ret;
}
'''



* todo: explain the application

# tester


