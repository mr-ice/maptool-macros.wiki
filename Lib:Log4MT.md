# Log4MT
Log4MT is a drop-in logging framework designed to provide granular control of macro logging. Two approaches are available: Passive - where logging can be managed for a token library without adding any new dependencies. Active - Implementers rely on Log4MT's logging functions in lieu of the core 'log' functions. Each choice has their own pros and cons. In addition to configurable logging control, Log4MT also provides profiling capability and call stack tracking.

### Installation
Log4MT is a token library with the same requirements as any other token library. No additional action is required in order to take advantage of the 'l4m' functions. However, in order to take advantage of passing log control, profiling, and call stack tracking, Meters must be installed. Meters can only be applied to macros that are called via a User Defined Function (UDF). Any library macros that are executed using the "classic" notation "[macro (MacrName@TokenLib): ]" do not support meters.

#### Installing Meters
1. Create or designate one non-token library on the map to be converted into a new library.
1. Execute the Log4MT macro "Install Meters".
1. When prompted, the first selection is to select the token library you want to install meters for.
1. The second selection is for the non-token library you designated at the beginning. Bear in mind that this activity will delete ALL macros that currently exist on the designated macro.

Once the installation process is complete, a new token library will be available labeled Lib:ProfilerProxy. It will have a wrapper macro for each UDF macro that is on the source token library. In addition, the wrapper macros will now overwrite the existing UDF definition to call the wrapper macro instead of the original macro. To revert the library's original UDF mappings, simply recycle the server or reload the campaign. Once this is done, the metered macros are disabled. They can be re-enabled by launching "Overwrite UDFs" on the Lib:ProfilerProxy token.

### Logging Configuration
Logging is configured via the "Configure Logging" macro on Lib:Log4MT. Launching it will bring up a dialog with a free-form text field (it may need to be resized manually to better view it):

(config macro)

The configuration is a JSON object where the Key is the logger to configure and the value is the log level to define.
#### Key
The logger key is in the format of 'logger.[category].[suffix]'. 
* Category - This is a user defined value. It can be anything keeping in mind "root" is a reserved value. Levels configured for root are globally applied.
* Suffix - "logger" is used to define standard (active & passive) macro logging. "entryexit" is used to define Entry/Exit (passive only) logging. 
#### Log Level
Five values are supported (case doesn't matter): ERROR, WARN, INFO, DEBUG, TRACE. For "logger" keys, the it defines the level of log events that will be displayed in the log file. Priority starts at ERROR and increases all the way to TRACE. Log events that are generated at the same or higher priority will be sent to the log file. For instance, if a log even is generated with "l4n.info", it will only be sent to the log if the associated category is configured with INFO, DEBUG, or TRACE. "entryexit" define the threshold for which entryExit logging messages. All entryExit logging will be generated at INFO, so setting an entryExit logger to WARN will suppress that logging for the given category while setting an entryExit logger to INFO or higher will allow that same logging.