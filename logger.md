HTTP requests are logged under _log_ directory with respect to date.

Important/Interesting stuff are logged into both MongoDB under _log_ collection and _winston.log_ under root directory.

To use winston logger:
* logger.log('info', 'stuff you want to log');
* logger.log('error', 'error you want to log');