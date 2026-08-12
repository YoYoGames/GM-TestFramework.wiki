You have the choice of running tests via the IDE, just like a regular GM project, or via the command line. This page describes how to achieve both routes.

> [!NOTE]
> The project is written in pure GML and therefore *should* work on all available GMS2 targets. Full GMRT support is forthcoming.

<br>
<hr>

## Running Tests From The IDE

When running the project from the IDE the vast majority of tests will run fine if you simply open the project and click run; however, be aware tests that require external servers to function (like HTTP tests) will not work without the additional step described in the "Launching The External Servers" section below.

> [!TIP]
> If you wish to only run a single test you can do so by:
>
> * Double-clicking the `objRunner` and then opening its Create event
> * Setting the macro `SINGLE_TEST_MODE` at the top of the file to be `true`
> * Setting the variable `single_test_path` to the path to the test you want to run (e.g.: `\<TestSuiteName\>@\<TestName\>` or `\<TestSuiteName\>`)

<br>

### Launching The External Servers

These servers are usually initialised and managed by the command line launcher route, and so if you want to test these areas you'll need to initialise the servers manually using the command below and _then_ run the project in GameMaker:

`python .\launcher.py runServer --proj-config-file "[YOUR CONFIG FILEPATH]"`

Replace the [YOUR CONFIG FILEPATH] bit (keep the double-quotes!) with the path you want to use for your .json config file - and if no config file exists already, then one will be written for you.

E.g.: `python .\launcher.py runServer --proj-config-file "C:\tf_config.json"`

This will start the servers and keep them running until the terminal window is focussed again and the spacebar is pressed.

<br>
<hr>

## Running Tests From the Command Line

> [!IMPORTANT]
> The command line framework launcher tool is compatible with x64 versions of Windows OS only and is available for Enterprise users only 
> 
> You'll also need to obtain an **Access Key** from [this access keys page on your account panel](https://gamemaker.io/account/access_keys) 

To run the launcher from the command line you need to have [Python](https://www.python.org/downloads/) installed, then follow these steps:

1. Run the `setup.bat` script, which will install all Python dependencies
2. Open Terminal and type `python launcher.py igorRunTests --config-file '[YOUR CONFIG FILEPATH]'`, then run that command

<br>

### Creating Your JSON Config File

The .json file you need to create should contain the following keys, but with the xxxxx values changed to however you need them to be set so the files are found on your PC.

```json
{
    "access-key": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
    "user-folder": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
    "runners": "vm,yyc",
    "targets": "windows|Local",
    "feed": "https://gms.yoyogames.com/Zeus-Runtime-NuBeta.rss",
    "project-path": "projects\\xUnit\\xUnit.yyp",
    "Logger.level": 20
}
```

* Valid names for the Runners key are "vm" and "yyc"
* Valid names for the Targets key are as follows (ensure you use the correct casing!): windows, mac, linux, android, ios, tvos, HTML5, ps4, ps5

<br>

### Overriding Your Config Via Commandline Args

The command line parameters listed below are optional and can be omitted if they are already specified in the configuration file; however, if provided again on the command line, be aware they will overwrite the corresponding values used in your configuration file.

* `-ak` followed by your **Access Key**
* `-uf` followed by a GameMaker user's folder path (e.g: `C:\Users\<User>\AppData\Roaming\GameMakerStudio2\<username>`)
* `-t` followed by a comma-separated list of target|device name pairs
* `-r` followed by a comma-separated list of runner names
* `-f` followed by the RSS feed to be used for retrieving the runtime (defaults to Betas)
* `-rv` followed by the version of the runtime to be tested (defaults to the latest release in the feed)
* `-h5r` followed by a path to your custom HTML5 scripts folder (defaults to the selected runtime's default HTML5 install)

<br>