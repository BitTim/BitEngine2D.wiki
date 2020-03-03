# Logger Class
The Logger Class is a class with static functions, which are used to log into a log file and into the console.
## Functions:
#### `std::string Logger::getTime(std::string format);`

This function is used to retrieve the current time and date in a specified format.
#### Parameters:
* `format` Specifies the output format of the time and date. The format follows standard `printf` formats, but can only contain exactly 6 `%d`, for `day, month, year, hour, minute, second`  in that order.

#### `void Logger::initLogFile();`

This function generates a path with filename based on the current time and date.

#### `void Logger::log(std::string tag, std::string message, bool silent = false);`

This function logs out a message with a timestamp and a tag. Sample output:

`(03.03.2020 - 20:43:21): [tag] message`

#### Parameters: 
* `tag`     Specifies the tag for the current log statement. See sample output.
* `message` Specifies the message for the current log statement. See sample output.
* `silent`  Specifies if the log should be silent. If `silent` is `false` the log statement will be inserted into the log file and will be printed into the terminal. If `silent` is `true`, the terminal output will be omitted. It defaults to `false`