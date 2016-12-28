HTTP requests are logged under "log" directory with respect to date.

Important stuff are logged to both MongoDB and winston.log under root directory.

To use winston logger:
* logger.log('info', 'stuff you want to log');
* logger.log('error', 'error you want to log');