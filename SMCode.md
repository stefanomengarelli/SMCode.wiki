# SMCode `Public class`

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`ApplicationPath`](#applicationpath)<br>Get or set application path. | `get, set` |
| `string``[]` | [`Arguments`](#arguments)<br>Get or set application passed arguments array (parameters). | `get, set` |
| `int` | [`ArgumentsCount`](#argumentscount)<br>Get application passed arguments array (parameters) count. | `get` |
| `string` | [`CR`](#cr)<br>Default carriage return. | `get, set` |
| `char` | [`CSVDelimiter`](#csvdelimiter)<br>Get or set CSV delimiter char. | `get, set` |
| `char` | [`CSVSeparator`](#csvseparator)<br>Get or set CSV separator char. | `get, set` |
| `bool` | [`ClientMode`](#clientmode)<br>Get or set client mode. | `get, set` |
| `string` | [`CommonPath`](#commonpath)<br>Get or set common path. | `get, set` |
| `string` | [`CurrencyFormat`](#currencyformat)<br>Currency format. | `get, set` |
| `string` | [`CurrencyPrecisionFormat`](#currencyprecisionformat)<br>Currency more accurate format. | `get, set` |
| `string` | [`DataPath`](#datapath)<br>Get or set data path. | `get, set` |
| [`SMDatabases`](./smcodesystem-SMDatabases) | [`Databases`](#databases)<br>Database connections collection. | `get, private set` |
| [`SMDateFormat`](./smcodesystem-SMDateFormat) | [`DateFormat`](#dateformat)<br>Get or set default date format. | `get, set` |
| `char` | [`DateSeparator`](#dateseparator)<br>Get or set date default separator char. | `get, set` |
| `string``[]` | [`DaysNames`](#daysnames)<br>Get days names string array. | `get, private set` |
| `string``[]` | [`DaysShortNames`](#daysshortnames)<br>Get days short names string array. | `get, private set` |
| `char` | [`DecimalSeparator`](#decimalseparator)<br>Get or set decimal separator. | `get, set` |
| `string` | [`DefaultLogFilePath`](#defaultlogfilepath)<br>Get or set default log file path. | `get, set` |
| `bool` | [`Demo`](#demo)<br>Get or set demonstration mode flag. | `get, set` |
| `string` | [`DesktopPath`](#desktoppath)<br>Get or set desktop path. | `get, set` |
| `DateTime` | [`DoEventsLast`](#doeventslast)<br>Get or set last do events datetime. | `get, set` |
| `double` | [`DoEventsTiming`](#doeventstiming)<br>Get or set default delay timing (in seconds) for DoEvents() function. | `get, set` |
| `string` | [`DocumentsPath`](#documentspath)<br>Get or set documents path. | `get, set` |
| [`SMEnvironment`](./smcodesystem-SMEnvironment) | [`Environment`](#environment)<br>.NET environment. | `get, private set` |
| `bool` | [`ErrorLog`](#errorlog)<br>Get or set error verbose flag. | `get, set` |
| `string` | [`ErrorMessage`](#errormessage)<br>Get or set last error message. | `get, set` |
| `Exception` | [`Exception`](#exception)<br>Get or set last exception. | `get, set` |
| `string` | [`ExceptionMessage`](#exceptionmessage)<br>Get or set last exception message as string. | `get` |
| `DateTime` | [`ExecutableDate`](#executabledate)<br>Get or set executable datetime. | `get, set` |
| `string` | [`ExecutableName`](#executablename)<br>Get or set executable name without extension. | `get, set` |
| `string` | [`ExecutablePath`](#executablepath)<br>Get or set executable path. | `get, set` |
| `int` | [`FileRetries`](#fileretries)<br>Get or set file operations retries time. | `get, set` |
| `double` | [`FileRetriesDelay`](#fileretriesdelay)<br>Get or set file operations retries delay. | `get, set` |
| `bool` | [`ForceExit`](#forceexit)<br>Get or set application force exit system flag. | `get, set` |
| `bool` | [`Initialized`](#initialized)<br>SMCode core class initialized flag. | `get, private set` |
| `bool` | [`Initializing`](#initializing)<br>SMCode core class initializing flag. | `get, private set` |
| `string` | [`InternalPassword`](#internalpassword)<br>Generic internal password. | `get, set` |
| `bool` | [`IsError`](#iserror)<br>Return true if last error instance contains error. | `get` |
| `string` | [`Language`](#language)<br>Get or set application selected language. | `get, set` |
| [`SMLogItem`](./smcodesystem-SMLogItem) | [`LastLog`](#lastlog)<br>Last log. | `get, private set` |
| `string` | [`LogAlias`](#logalias)<br>Get or set log database alias. | `get, set` |
| `bool` | [`LogBusy`](#logbusy)<br>Get or set log busy flag. | `get, set` |
| `int` | [`LogFileMaxHistory`](#logfilemaxhistory)<br>Get or set log max history files. | `get, set` |
| `long` | [`LogFileMaxSize`](#logfilemaxsize)<br>Get or set log max file size. | `get, set` |
| `string` | [`LogLine`](#logline)<br>Get or set log line. | `get, set` |
| `string` | [`LogSeparator`](#logseparator)<br>Get or set log separator. | `get, set` |
| `string` | [`MacroPrefix`](#macroprefix)<br>Get or set macro prefix (default %%). | `get, set` |
| `string` | [`MacroSuffix`](#macrosuffix)<br>Get or set macro suffix (default %%). | `get, set` |
| `string` | [`MainAlias`](#mainalias)<br>Main database alias (default: MAIN). | `get, set` |
| `int` | [`MaxInteger32`](#maxinteger32)<br>Get max signed integer 32 value. | `get, private set` |
| `int` | [`MaxLoadFileSize`](#maxloadfilesize)<br>Get or set max load file size in bytes (default 16MB). | `get, set` |
| `char``[]` | [`MemoTrimChars`](#memotrimchars)<br>Get or set memo trim char array. | `get, set` |
| `double` | [`MemoryReleaseDelay`](#memoryreleasedelay)<br>Get or set memory release delay in seconds. | `get, set` |
| `DateTime` | [`MemoryReleaseNext`](#memoryreleasenext)<br>Get or set next memory release time. | `get, set` |
| `string``[]` | [`MonthsNames`](#monthsnames)<br>Get months names string array. | `get, private set` |
| `string``[]` | [`MonthsShortNames`](#monthsshortnames)<br>Get months short names string array. | `get, private set` |
| `string` | [`OEM`](#oem)<br>OEM id. | `get, set` |
| [`SMDictionary`](./smcodesystem-SMDictionary) | [`Parameters`](#parameters)<br>Application configuration parameters. | `get, private set` |
| `string` | [`QuantityFormat`](#quantityformat)<br>Quantity format. | `get, set` |
| `string` | [`QuantityPrecisionFormat`](#quantityprecisionformat)<br>Quantity more accurate format. | `get, set` |
| `Random` | [`Random`](#random)<br>Random generator instance. | `get, private set` |
| [`SMResources`](./smcodesystem-SMResources) | [`Resources`](#resources)<br>Application resources manager. | `get, private set` |
| `int` | [`RotorCount`](#rotorcount)<br>Get or set rotor counter. | `get, set` |
| `string` | [`RotorKey`](#rotorkey)<br>Get or set rotor last key. | `get, set` |
| `string` | [`SessionUID`](#sessionuid)<br>Session UID. | `get, private set` |
| `bool` | [`StopNow`](#stopnow)<br>Get or set stop now system flag. | `get, set` |
| `string` | [`TableName`](#tablename)<br>Get or set cache db table name. | `get, set` |
| `string` | [`TempPath`](#temppath)<br>Get or set temporary path. | `get, set` |
| `bool` | [`Test`](#test)<br>Get or set test mode flag. | `get, set` |
| `Encoding` | [`TextEncoding`](#textencoding)<br>Get or set text string encoding mode. | `get, set` |
| `char` | [`ThousandSeparator`](#thousandseparator)<br>Get or set thousand separator. | `get, set` |
| `char` | [`TimeSeparator`](#timeseparator)<br>Get or set time separator char. | `get, set` |
| `char` | [`TrailingChar`](#trailingchar)<br>Get or set trailing char. | `get, set` |
| `int` | [`UniqueIdBaseYear`](#uniqueidbaseyear)<br>Get unique id base year. | `get, private set` |
| `int` | [`UniqueIdLength`](#uniqueidlength)<br>Get unique id length. | `get, private set` |
| [`SMUser`](./smcodesystem-SMUser) | [`User`](#user)<br>Current user. | `get, private set` |
| `string` | [`UserDocumentsPath`](#userdocumentspath)<br>Get or set user documents path. | `get, set` |
| `string` | [`Version`](#version)<br>Get or set application version. | `get, set` |
| `int` | [`Year2DigitCentury`](#year2digitcentury)<br>2 digit year century. | `get, set` |
| `int` | [`Year2DigitLeap`](#year2digitleap)<br>2 digit year leap. | `get, set` |

#### Public Static properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`RootPath`](#rootpath)<br>Get or set static root path. | `get, set` |
| [`SMCode`](smcodesystem-SMCode) | [`SM`](#sm)<br>Get or set last application instance created. | `get, set` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `string` | [`About`](#about)()<br>Return executable about string with version and date. |
| `int` | [`Abs`](#abs-13)(`...`)<br>Returns absolute value of integer. |
| `string` | [`AddCSV`](#addcsv-15)(`...`)<br>Return CSV string adding value. |
| `DateTime` | [`AddMonths`](#addmonths)(`DateTime` _DateTime, `int` _Months)<br>Return date adding months. |
| `string` | [`After`](#after)(`string` _String, `string` _SubString)<br>Returns part of string after first recourrence of sub string. <br>            If sub string is not present returns empty string. |
| `bool` | [`AppendString`](#appendstring)(`string` _FileName, `string` _Text, `Encoding` _Encoding, `int` _FileRetries)<br>Append text string content to text file specified by file name.<br>            Returns true if succeed. |
| `string` | [`Argument`](#argument)(`int` _ArgumentIndex)<br>Return argument by index or empty string if not found. |
| `byte` | [`Asc`](#asc-12)(`...`)<br>Returns ASCII code of char. |
| `int` | [`AscU`](#ascu-12)(`...`)<br>Returns Unicode code of char. |
| `string` | [`Base64Decode`](#base64decode)(`string` _String)<br>Returns string decoded base64. |
| `byte``[]` | [`Base64DecodeBytes`](#base64decodebytes)(`string` _String)<br>Returns string decoded base64. |
| `string` | [`Base64Encode`](#base64encode)(`string` _String)<br>Returns string encoded base64. |
| `string` | [`Base64EncodeBytes`](#base64encodebytes)(`byte``[]` _Bytes)<br>Returns string encoded base64. |
| `long` | [`BaseToInt`](#basetoint)(`string` _Value, `string` _BaseChars)<br>Returns long integer corresponding the value represented by string with digit of base chars. |
| `string` | [`Before`](#before)(`string` _String, `string` _Substring)<br>Returns part of string before first recurrence of substring. <br>            If subString is not present returns empty string. |
| `int` | [`BinToInt`](#bintoint-12)(`...`)<br>Returns integer value of binary string. |
| `object` | [`Blank`](#blank)(`DataColumn` _DataColumn)<br>Return correct blank value for data column type. |
| `bool` | [`Browse`](#browse)(`string` _URL)<br>Call OS shell to browse url. |
| `string` | [`Btw`](#btw)(`string` _String, `string` _BeginSubstring, `string` _EndSubstring)<br>Returns part of string between begin substring and ending substring.<br>            If one of two substrings are not present returns empty string. |
| `string` | [`BtwU`](#btwu)(`string` _String, `string` _BeginSubstring, `string` _EndSubstring)<br>Returns part of string between begin substring and <br>            ending substring without uppercase/lowercase matching. <br>            If one of two substrings are not present returns empty string. |
| `string` | [`CacheRead`](#cacheread)(`string` _Section, `string` _ParameterId, `int` _ExpirationDays)<br>Return cached value of parameter with id in to section. <br>            If expire is greater than zero function will return empty string<br>            if value is older than these days. |
| `bool` | [`CacheWrite`](#cachewrite)(`string` _Section, `string` _ParameterId, `string` _Value)<br>Write cached value of parameter with id in to section. |
| `string` | [`CalculateCIN`](#calculatecin)(`string` _ABI, `string` _CAB, `string` _CC)<br>Returns true if the CIN code passed is valid in relation to the ABI, CAB <br>            and current account number parameters passed. If the passed string is empty, <br>            it returns the passed value. |
| `string` | [`Cat`](#cat-13)(`...`)<br>Returns string passed adding new string divided by separator. |
| `bool` | [`ChangeDir`](#changedir)(`string` _Path)<br>Set current directory to dir path. |
| `string` | [`ChangeExtension`](#changeextension)(`string` _FilePath, `string` _NewExtension)<br>Returns the full file path changing extension in new extension. |
| `int` | [`CheckSum`](#checksum)(`string` _String)<br>Returns integer string checksum (0-9999). |
| `char` | [`Chr`](#chr)(`int` _AsciiCode)<br>Returns ASCII char with code. |
| `int` | [`ChrCount`](#chrcount)(`string` _String, `char` _Char)<br>Returns how many char founded in string. |
| `char` | [`ChrLoop`](#chrloop)(`string` _String, `int` _Index)<br>Returns char in string s with circular position index. |
| `bool` | [`ChrRepeated`](#chrrepeated)(`string` _String)<br>Return true if string has repeated chars. |
| `string` | [`ChrReplace`](#chrreplace-12)(`...`)<br>Returns string with all occurrences of old char replaced by new char. |
| `int` | [`ChrToInt`](#chrtoint)(`char` _Char)<br>Returns integer value of number represented in char. |
| `char` | [`ChrU`](#chru)(`int` _Unicode)<br>Returns Unicode char with code. |
| `string``[]` | [`Clone`](#clone)(`string``[]` _Array)<br>Return a new array with same elements of passed. |
| `string` | [`Coalesce`](#coalesce)(`string` _String0, `string` _String1, `string` _String2, `string` _String3, `string` _String4, `string` _String5, `string` _String6, `string` _String7, `string` _String8, `string` _String9, `string` _String10, `string` _String11, `string` _String12, `string` _String13, `string` _String14, `string` _String15)<br>Return first string not null or empty string if not found. |
| `string` | [`CodiceFiscale`](#codicefiscale)(`string` _Cognome, `string` _Nome, `string` _Sesso, `DateTime` _DataNascita, `string` _CodiceComune)<br>Returns the tax code calculated with the parameters passed or an empty string if invalid. |
| `string` | [`CodiceFiscaleCheck`](#codicefiscalecheck)(`string` _CodiceFiscale)<br>Returns the part of the tax code relating to the control code or an empty string if invalid. |
| `string` | [`CodiceFiscaleCognome`](#codicefiscalecognome)(`string` _Cognome)<br>Returns the part of the tax code relating to the surname or an empty string if invalid. |
| `string` | [`CodiceFiscaleDate`](#codicefiscaledate)(`DateTime` _DataNascita, `string` _Sesso)<br>Returns the part of the tax code relating to the date of birth and gender or an empty string if invalid. |
| `string` | [`CodiceFiscaleNome`](#codicefiscalenome)(`string` _Nome)<br>Returns the part of the tax code relating to the name or an empty string if invalid. |
| `string` | [`CodiceFiscaleSex`](#codicefiscalesex)(`string` _CodiceFiscale)<br>Returns the sex of the subject represented by tax code. |
| `string` | [`Combine`](#combine-12)(`...`)<br>Returns a string containing full path of file name, in file path directory and with file extension. |
| `long` | [`Compare`](#compare-12)(`...`)<br>Compare date including time (up to seconds) if specified and return more than zero if date A is greater than date B,<br>            less than zero if date B is greater than date A, zero if date A and date B are the same value. |
| `int` | [`Count`](#count-13)(`...`)<br>Count how many items in string array can be converted in boolean value passed. |
| `string` | [`CurrentDir`](#currentdir)()<br>Returns full path of actual current directory. |
| `DateTime` | [`Date`](#date-12)(`...`)<br>Returns current date value without time. |
| `int` | [`DayOfTheWeek`](#dayoftheweek)(`DateTime` _DateTime)<br>Returns day ordinal number of the week (monday=1, sunday=7, ISO 8601). |
| `int` | [`Days`](#days)(`DateTime` _FromDate, `DateTime` _ToDate)<br>Returns days count between dates. |
| `string` | [`DecodeHtml`](#decodehtml)(`string` _String)<br>Decode string containing HTML entities in actual characters. |
| `string` | [`Dinky`](#dinky)(`string` _Value)<br>Return string replacing some letters with numbers (not biunivocal). |
| `bool` | [`DivMod`](#divmod)(`int` _Dividend, `int` _Divisor, ref `int` _Result, ref `int` _Remainder) |
| `string` | [`DnsIP`](#dnsip)(`string` _Host, `int` _ExpirationDays)<br>Returns IP of host name resolved calling DNS.<br>            If expiration days is greater than 0 function will return cached<br>            result if not elapses these days. |
| `bool` | [`DoEvents`](#doevents)(`double` _DoEventsDelay)<br>Process application events if since last time are passed at least <br>            passed seconds or with default timing if omitted. |
| `bool` | [`Download`](#download-12)(`...`)<br>Download URL from web and save it in to localFile file.<br>            Returns true if succeed. |
| `bool` | [`DownloadAsync`](#downloadasync-12)(`...`)<br>Asyncronous download of URL from web in to localFile file.<br>            Returns true if succeed. Using domain name DNS will be used blocking main thread<br>            for a while. Using direct IP reference function will be truly asyncronous. |
| `string` | [`DownloadString`](#downloadstring)(`string` _URL)<br>Download URL from web and return it as string.<br>            If function fails return empty string. |
| `DriveInfo` | [`DriveInfo`](#driveinfo)(`char` _Drive)<br>Return drive info. |
| `string` | [`DriveLabel`](#drivelabel)(`char` _Drive)<br>Return drive label. |
| `long` | [`DriveSize`](#drivesize)(`char` _Drive)<br>Return drive size or -1 if error. |
| `long` | [`DriveSpace`](#drivespace)(`char` _Drive)<br>Return drive free space or -1 if error. |
| `string` | [`EAN13CheckSum`](#ean13checksum)(`string` _EanCode)<br>Return checksum for EAN code. |
| `string` | [`EAN13Fix`](#ean13fix)(`string` _EanCode)<br>Return EAN code with right checksum. |
| `DateTime` | [`Easter`](#easter)(`int` _Year)<br>Returns easter date of year. |
| `bool` | [`Empty`](#empty-15)(`...`)<br>Return true if date is null or empty (minimum value). |
| `string` | [`EncodeHtml`](#encodehtml)(`string` _Value, `char` _ReplaceSpecialCharsWith)<br>Esegue la codifica forte in HTML rimpiazzando i singoli apici con "<br>            e i doppi con ". |
| `string` | [`Ending`](#ending-13)(`...`)<br>Returns value description ending based on quantity. |
| `void` | [`Error`](#error-13)(`...`)<br>Clear last error. |
| `string` | [`ErrorStr`](#errorstr)(`string` _Prefix, `bool` _IncludeException)<br>Return error message after prefix and including exception if specified. |
| `string` | [`Escape`](#escape)(`string` _String)<br>Return string escaping limited special chars. |
| `string` | [`Extract`](#extract-12)(`...`) |
| `string` | [`ExtractArgument`](#extractargument)(ref `string` _String, `string` _Separators, `bool` _IncludeSeparator) |
| `string` | [`ExtractCSV`](#extractcsv)(ref `string` _CSV) |
| `string` | [`ExtractDigits`](#extractdigits)(ref `string` _String, `int` _DigitsCount, `bool` _Hexadecimal) |
| `string` | [`ExtractLine`](#extractline-12)(`...`) |
| `string` | [`ExtractVersion`](#extractversion-12)(`...`)<br>Returns the version string entire version up to version level. <br>            Version numbers will be unaffected. |
| `bool` | [`FileCopy`](#filecopy)(`string` _SourceFile, `string` _TargetFile, `int` _FileRetries)<br>Copy file retrying if fail which path is specified in source file <br>            to path target file eventually overwriting existing file with same name. <br>            If not succeed, retry for specified times. Returns true if succeed. |
| `DateTime` | [`FileCreated`](#filecreated)(`string` _FileName, `int` _FileRetries)<br>Returns the datetime of file creation data. |
| `DateTime` | [`FileDate`](#filedate-12)(`...`)<br>Returns the datetime of last changes about file located in file name path. |
| `bool` | [`FileDelete`](#filedelete)(`string` _FileName, `int` _FileRetries)<br>Delete file specified retrying for settings planned times. Return true if succeed. |
| `Encoding` | [`FileEncoding`](#fileencoding-12)(`...`)<br>Determines a text file's encoding by analyzing its byte order mark (BOM).<br>            Defaults to ASCII when detection of the text file's endianness fails. |
| `bool` | [`FileExists`](#fileexists)(`string` _FileName, `int` _FileRetries)<br>Return true if file specified exists. |
| `string` | [`FileExtension`](#fileextension)(`string` _FilePath)<br>Returns the extension of file path file without starting comma. |
| `string` | [`FileHistory`](#filehistory-12)(`...`)<br>Find simple history backup file name with - Copy (#) suffix. |
| `void` | [`FileHistoryWipe`](#filehistorywipe)(`string` _FileName, `int` _MaximumFiles)<br>Wipe history backup of file specified mantaining a maximum-1 of files. |
| `FileInfo``[]` | [`FileList`](#filelist-12)(`...`)<br>Returns FileInfo array of all file matches file path or null if function fails. |
| `bool` | [`FileMove`](#filemove)(`string` _OldFile, `string` _NewFile, `int` _FileRetries)<br>Try to move the file located in to old file path in to new file path <br>            retrying for passed times. Returns true if succeed. |
| `string` | [`FileName`](#filename)(`string` _FullPath)<br>Returns the name of file specified in file path, with extension. |
| `string` | [`FileNameWithoutExt`](#filenamewithoutext)(`string` _FullPath)<br>Returns the name of file specified in file path, without extension. |
| `string` | [`FilePath`](#filepath)(`string` _FullPath)<br>Returns directory path of file specified in full file path. |
| `long` | [`FileSize`](#filesize)(`string` _FileName, `int` _FileRetries)<br>Returns the size of file specified or -1 if does not exists. |
| `string` | [`FileTimeStamp`](#filetimestamp-13)(`...`)<br>Return a string containing a timestamp with format <br>            "yyyy-MM-dd_hhmmss_fff" suitable for file naming usage. |
| `List`&lt;`string`&gt; | [`FileTimeStampList`](#filetimestamplist)(`string` _FileName)<br>Return a list of history files (with timestamp) with same file name. |
| `bool` | [`FilesDelete`](#filesdelete)(`string` _Path)<br>Delete files that matches the file path.<br>            Returns true if succeed. |
| `int` | [`Find`](#find-13)(`...`) |
| `string` | [`First`](#first-12)(`...`)<br>Return first string of array or empty string if null or empty array. |
| `string` | [`FirstExists`](#firstexists)(`string``[]` _FileNames, `string` _DefaultFileName)<br>Return first existing file name of specified in array or default if none exists. |
| `DateTime` | [`FirstOfMonth`](#firstofmonth)(`DateTime` _DataTime)<br>Returns first day of date month. |
| `DateTime` | [`FirstOfWeek`](#firstofweek)(`DateTime` _DateTime)<br>Returns first day of date week. |
| `DateTime` | [`FirstOfYear`](#firstofyear)(`DateTime` _DateTime)<br>Returns first day of date year. |
| `string` | [`FixDate`](#fixdate-12)(`...`)<br>Returns string fixed to properly represent date value with <br>            format and including time as specified, or empty string if is empty <br>            or represent an invalid date. |
| `string` | [`FixList`](#fixlist)(`string` _ValuesList, `string` _Separators, `bool` _TrimSpaces, `bool` _RemoveDouble)<br>Return fixed list of values corresponding to parameters. |
| `string` | [`FixPath`](#fixpath)(`string` _Path, `char` _TrailingChar)<br>Return fixed path without ending trailing char or default trailing char if omitted. |
| `string` | [`FixTime`](#fixtime)(`string` _String)<br>Returns string fixed to properly represent time value,<br>            or empty string if is empty or represent an invalid datetime. |
| `string` | [`Flat`](#flat)(`string` _String)<br>Return string replacing carriage-returns and tabs with spaces. |
| `bool` | [`FolderExists`](#folderexists)(`string` _Path, `int` _FileRetries)<br>Returns true if folder path exists. |
| `DirectoryInfo``[]` | [`FolderList`](#folderlist)(`string` _Path, `int` _FileRetries)<br>Returns DirectoryInfo array of all folders <br>            matches path or null if function fails. |
| `bool` | [`ForceFolders`](#forcefolders)(`string` _Path, `int` _FileRetries)<br>Create folders included in file path if does not exists.<br>            Returns true if succeed. |
| `string` | [`ForcePath`](#forcepath)(`string` _Path)<br>Return path and try to create if not exists. Return always passed path. |
| `string` | [`Format`](#format)(`string` _String, `string` _Format)<br>Returns string formatted by format parameter which can assume special values as:<br>            if start by 0 or # will be formatted as common double value number format string; <br>            &D, &DATE for date format;<br>            $,&CUR for currency format;<br>            &CURNZ for currency format, empty if zero;<br>            !,&UPPER for uppercase format; <br>            &HM for HH:MM time format; <br>            &T, &HMS, &TIME for HH:MM:SS time format; <br>            &DT, &DATETIME for datetime format;<br>            &DU, &DURATION for duration format HHHHHH:MM:SS:ZZZ;<br>            &DUS, &DURATIONSEC for duration format HHHHHH:MM:SS;<br>            &DUM, &DURATIONMIN for duration format HHHHHH:MM;<br>            &DUMNZ for duration format HHHHHH:MM or string empty if zero;<br>            &DUC, &DURATIONCENT for duration format HHHHHH.CC;<br>            &DUD, &DURATIONDAY for duration format DDDD.CC;<br>            &LOWER for lowercase format;<br>            &CUR+ for currency more accurate format;<br>            &CUR+NZ for currency more accurate format, empty if zero;<br>            &QTY for quantity format;<br>            &QTYNZ for quantity format, empty if zero;<br>            &QTY+ for quantity more accurate format;<br>            &QTY+NZ for quantity more accurate format, empty if zero;<br>            &EU, &EUR, &EURO for euro money format; <br>            &EUNZ, &EURNZ, &EURONZ for euro money format with empty string if zero; <br>            &USD, &DOLLAR for US dollar money format; <br>            &USDNZ, &DOLLARNZ for US dollar money format with empty string if zero. |
| `double` | [`Frac`](#frac)(`double` _Value)<br>Returns fractional part of double precision value. |
| `byte``[]` | [`FromHexBytes`](#fromhexbytes)(`string` _Value)<br>Return an array of byte corresponding to hex couple of string. |
| `string` | [`FromHexDump`](#fromhexdump)(`string` _HexDump, `string` _Password)<br>Returns string from hexdump decoded with password. |
| `string` | [`FromHexMask`](#fromhexmask)(`string` _HexMask, `string` _Password)<br>Return string from hex mask and decrypted with password. |
| `string` | [`GUID`](#guid)()<br>Return string containing new GUID. |
| `string` | [`Gender`](#gender)(`string` _Sex, `string` _IfMale, `string` _IfFemale, `string` _IfNeutral)<br>Returns a string based on the user's gender. |
| `string` | [`GetConsonants`](#getconsonants)(`string` _String)<br>Return only consonants of passed string. |
| `string` | [`GetDigits`](#getdigits)(`string` _String, `bool` _Decimals)<br>Returns a string containing only numeric valid characters of string <br>            considering decimal if specified. |
| `string` | [`GetValidChars`](#getvalidchars)(`string` _String, `string` _ValidChars)<br>Returns string containing only characters included in valid chars. |
| `string` | [`GetVocals`](#getvocals)(`string` _String)<br>Return only vocals of passed string. |
| `void` | [`GoogleMaps`](#googlemaps-12)(`...`)<br>Open Google Maps url with request query. |
| `string` | [`HashMD5`](#hashmd5-13)(`...`)<br>Return MD5 hash about bytes array. |
| `string` | [`HashMD5File`](#hashmd5file)(`string` _FileName, `int` _FileRetries)<br>Return MD5 hash about file. |
| `string` | [`HashSHA256`](#hashsha256-13)(`...`)<br>Return SHA256 hash about bytes array. |
| `string` | [`HashSHA256File`](#hashsha256file)(`string` _FileName, `int` _FileRetries)<br>Return SHA256 hash about file. |
| `string` | [`HexSum`](#hexsum)(`string` _String)<br>Returns one digits hex check sum of string. |
| `string` | [`HttpPrefix`](#httpprefix)(`string` _URL)<br>Return URL adding http:// at start if not present any prefix. |
| `int` | [`Iif`](#iif-14)(`...`)<br>Returns one of integer specified for test if true or false. |
| `double` | [`InchToMm`](#inchtomm)(`double` _Inches)<br>Returns millimeters corresponding inches. |
| `string` | [`Indent`](#indent)(`string` _String, `string` _Indent, `int` _Shift)<br>Indent lines included in string. |
| `void` | [`InitializeCSV`](#initializecsv)()<br>Initialize SMSharp CSV management functions. |
| `void` | [`InitializeDate`](#initializedate)()<br>Initialize date and time class environment. |
| `void` | [`InitializeErrors`](#initializeerrors)()<br>Initialize error management class environment. |
| `void` | [`InitializeIO`](#initializeio)()<br>Initialize I/O class environment. |
| `void` | [`InitializeMath`](#initializemath)()<br>Initialize settings class environment. |
| `void` | [`InitializePath`](#initializepath)()<br>Initialize path class environment. |
| `void` | [`InitializeStrings`](#initializestrings)()<br>Initialize string class environment. |
| `void` | [`InitializeSystem`](#initializesystem)()<br>Initialize static system class environment. |
| `void` | [`InitializeUniqueId`](#initializeuniqueid)()<br>Initialize 12 chars unique id static class environment. |
| `void` | [`Initialize_Zip`](#initializezip)()<br>Initialize zip environment (no dependencies). |
| `string` | [`InsBtw`](#insbtw)(`string` _String, `string` _NewString, `string` _Substring1, `string` _Substring2)<br>Returns string with the part between substring1 and substring2 replaced by new string.<br>            If substring1 are not present returns string with sequence substring1+new string+substring2 added. |
| `string` | [`InsBtwU`](#insbtwu)(`string` _String, `string` _NewString, `string` _Substring1, `string` _Substring2)<br>Returns string with the part between substring1 and substring2 replaced by new string.<br>            If substring1 are not present returns string with sequence substring1+new string+substring2 added.<br>            Substring1 and substring2 case match is ignored. |
| `double` | [`Int`](#int-12)(`...`)<br>Returns integer part of double precision value. |
| `string` | [`IntToBase`](#inttobase)(`long` _Value, `string` _BaseChars)<br>Returns string value representing the value with base chars digits. |
| `void` | [`IntToBinArray`](#inttobinarray)(`int` _Value, `bool``[]` _Array)<br>Setting elements of boolean array matching integer (max 16 bit). <br>            First element is less significant. |
| `uint` | [`IntToUInt`](#inttouint)(`int` _Value)<br>Convert integer value in to unsigned integer. |
| `string` | [`Invert`](#invert)(`string` _String)<br>Returns inverted string. |
| `bool` | [`IsAlpha`](#isalpha)(`string` _String)<br>Returns true if all characters included in string are alphabet characters. |
| `bool` | [`IsAlphaNum`](#isalphanum)(`string` _String)<br>Returns true if all characters included in string are alphabet characters or digits. |
| `bool` | [`IsCharSet`](#ischarset)(`string` _String, `string` _CharSet)<br>Returns true if all characters included in string are included in passed char set. |
| `bool` | [`IsDebugger`](#isdebugger)()<br>Return true if debugger attached. |
| `bool` | [`IsDigits`](#isdigits)(`string` _String)<br>Returns true if all characters included in string are digits. |
| `bool` | [`IsEmail`](#isemail)(`string` _EmailAddress, `bool` _AllowEmpty)<br>Return true if string contains a valid e-mail address. |
| `bool` | [`IsHex`](#ishex)(`string` _String)<br>Returns true if all characters included in string are hex digits. |
| `bool` | [`IsHexMask`](#ishexmask)(`string` _String)<br>Return true if string is hex masked string with format: {h1h2h3...hnk} where h# is 2 cipher hex code<br>            and k is h1..hn 1 hex digit checksum. |
| `DateTime` | [`LastOfMonth`](#lastofmonth)(`DateTime` _DateValue)<br>Returns the date of last day of date month. |
| `DateTime` | [`LastOfWeek`](#lastofweek)(`DateTime` _DateValue)<br>Returns the last day of date week. |
| `DateTime` | [`LastOfYear`](#lastofyear)(`DateTime` _DateValue)<br>Returns the last day of date year. |
| `bool` | [`LeapYear`](#leapyear)(`int` _Year)<br>Returns true if year is a leap year. |
| `string` | [`Left`](#left)(`string` _String, `int` _Length)<br>Returns first length characters of string from left. |
| `void` | [`LoadCSVSettings`](#loadcsvsettings)()<br>Load CSV settings from default application INI file. |
| `byte``[]` | [`LoadFile`](#loadfile)(`string` _FileName, `int` _FileRetries)<br>Returns array of bytes with file content (see MaxLoadFileSize). |
| `string` | [`LoadString`](#loadstring-12)(`...`)<br>Returns a string containing all chars of text file with encoding. |
| `string` | [`LocalIP`](#localip-12)(`...`)<br>Return a string with local IP. |
| `bool` | [`Log`](#log-13)(`...`)<br>Write log on log file, log file path is empty write log on default application log file. |
| [`SMLogType`](./smcodesystem-SMLogType) | [`LogType`](#logtype-12)(`...`)<br>Return 3 chars length string representing log type. |
| `int` | [`Login`](#login)(`string` _UserId, `string` _Password)<br>Perform user login with user-id and password. Log details can be specified as parameters.<br>            Return 1 if success, 0 if fail or -1 if error. |
| `int` | [`LoginById`](#loginbyid)(`int` _Id, `string` _Details)<br>Perform user login with id. Log details can be specified as parameters.<br>            Return 1 if success, 0 if fail or -1 if error. |
| `int` | [`LoginByTaxCode`](#loginbytaxcode)(`string` _TaxCode, `string` _Details)<br>Perform user login by tax code. Log details can be specified as parameters.<br>            Return 1 if success, 0 if fail or -1 if error. |
| `int` | [`LoginByUid`](#loginbyuid)(`string` _Uid, `string` _Details)<br>Perform user login with uid. Log details can be specified as parameters.<br>            Return 1 if success, 0 if fail or -1 if error. |
| `bool` | [`LoginEvent`](#loginevent)([`SMLogItem`](./smcodesystem-SMLogItem) _LogItem, [`SMUser`](./smcodesystem-SMUser) _User)<br>Perform login event if defined. |
| `string` | [`Lower`](#lower)(`string` _String)<br>Returns string converted in lowercase. |
| `string` | [`Machine`](#machine)()<br>Returns the name of local computer where runs application. |
| `string` | [`Macros`](#macros-12)(`...`)<br>Replace value macros with current values. |
| `string` | [`MacrosDatabase`](#macrosdatabase)(`string` _Value, [`SMDatabase`](./smcodesystem-SMDatabase) _Database)<br>Replace database macros.<br>            DBHOST     = database host<br>            DATABASE   = database name<br>            DBPATH     = data path<br>            DBUSER     = database user name<br>            DBPASSWORD = database user password<br>            MDBPATH    = access mdb database path<br>            DBTIMEOUT  = database connection timeout<br>            DBCMDTOUT  = database command timeout |
| `string` | [`MacrosSystem`](#macrossystem)(`string` _Value)<br>Replace system macros.<br>            APPLPATH   = application path<br>            COMMPATH   = common path<br>            DATAPATH   = data path<br>            DESKPATH   = user desktop path<br>            DOCSPATH   = common documents path<br>            EXECNAME   = executable name without extension<br>            EXECPATH   = executable path<br>            MACHINE    = current PC name<br>            MYDOCSPATH = user documents path<br>            TEMPPATH   = application temporary files path<br>            USER       = application logged user id<br>            SYSUSER    = system logged user id<br>            VERSION    = application version |
| `bool` | [`MailTo`](#mailto)(`string` _Address, `string` _BCC)<br>Call OS shell to send an email to address. |
| `int` | [`Match`](#match)(`string``[]` _Search, `string``[]` _Target, `bool` _IgnoreCase, `bool` _Trim)<br>Return index of first target element matching one of seach items, or -1 if not found. |
| `byte` | [`Max`](#max-15)(`...`)<br>Return greater value between a and b. |
| `bool` | [`MaxDate`](#maxdate)(`DateTime` _DateTime)<br>Returns true if date is equal or greater than maximum value. |
| `bool` | [`MemoryRelease`](#memoryrelease)(`bool` _ForceRelease)<br>Call Garbage Collector memory collect if elapsed <br>            MemoryReleaseDelay seconds from last. |
| `string` | [`Merge`](#merge-13)(`...`)<br>Returns a string with path 1 and path 2 merged considering trailing char. <br>            Paths will be normalized to trailing char replacing all \ and / chars with it. |
| `string` | [`Mid`](#mid)(`string` _String, `int` _Index, `Nullable`&lt;`int`&gt; _Length) |
| `string` | [`MimeType`](#mimetype)(`string` _FileName)<br>Return MIME type of file passed. |
| `byte` | [`Min`](#min-15)(`...`)<br>Return lesser value between a and b. |
| `bool` | [`MinDate`](#mindate)(`DateTime` _DateTime)<br>Returns true if date is null or minimum value. |
| `double` | [`MmToInch`](#mmtoinch)(`double` _Millimeters)<br>Returns inches value corresponding millimeters. |
| `int` | [`MmToTwips`](#mmtotwips)(`int` _Millimeters)<br>Returns twips value correspondig millimeters. |
| `int` | [`Months`](#months)(`DateTime` _StartDate, `DateTime` _EndDate)<br>Returns months between start date and end date. |
| `bool` | [`MoveFolder`](#movefolder)(`string` _FolderPath, `string` _NewPath, `int` _FileRetries)<br>Move directory indicate by dir path and all subdirs to a new path (no retries). <br>            Returns true if succeed. |
| `bool` | [`NetworkAvailable`](#networkavailable)()<br>Return true if any network connection interface is available. |
| [`SMParser`](./smcodesystem-SMParser) | [`NewParser`](#newparser)()<br>Restituisce una nuova istanza di parser. |
| `DateTime` | [`Now`](#now)()<br>Returns current date and time value. |
| `double` | [`NumExp`](#numexp)(`double` _Value, `double` _Power)<br>Returns value raised by power. |
| `string` | [`OS`](#os)()<br>Returns a string with current OS version description as: 95, 98, 98SE<br>            ME, NT, 2000, XP, VISTA, WINDOWS7, WINDOWS8, WINDOWS10 or empty string if fails.<br>            To let function work properly add application manifest file and remove <br>            remarks on windows 8 and windows 10 compatibility items. |
| `string` | [`OnApplicationPath`](#onapplicationpath-12)(`...`)<br>Return full path of file name, on application folder. |
| `string` | [`OnDataPath`](#ondatapath-12)(`...`)<br>Return full path of file name, on data folder. |
| `string` | [`OnLibraryPath`](#onlibrarypath-12)(`...`)<br>Return full path of file name, on library folder. |
| `string` | [`OnRootPath`](#onrootpath-12)(`...`)<br>Return full path of file name, on root folder. |
| `void` | [`Output`](#output)(`string` _Message)<br>Se si è in modalità di debug scrive il messaggio passato<br>            sulla finestra di output. |
| `string` | [`PadL`](#padl)(`string` _String, `int` _Length, `char` _FillChar)<br>Returns a string long length characters aligned to right and eventually filled with chars on the left. |
| `string` | [`PadR`](#padr)(`string` _String, `int` _Length, `char` _FillChar)<br>Returns a string long length characters aligned to left and eventually filled with chars on the right. |
| `double` | [`Parse`](#parse)(`string` _Formula)<br>Restituisce il risultato del parser con la formula passata. |
| `int` | [`Percent`](#percent-17)(`...`)<br>Returns percent value related to max. |
| `bool` | [`Ping`](#ping)(`string` _HostAddress, `int` _TimeOut)<br>Exec a ping forward hostAddress with timeOut seconds for max waiting.<br>            Returns true if succeed. |
| `int` | [`Pos`](#pos-13)(`...`)<br>Returns position of first char in to string seeking from left to right. <br>            The function returns -1 if char is not found. |
| `int` | [`PosR`](#posr-13)(`...`)<br>Returns position of first char in to string seeking from right to left. <br>            The function returns -1 if char is not found. |
| `int` | [`PosU`](#posu)(`string` _String, `string` _Substring)<br>Return position of first occurrence of substring in string ignoring uppercase and lowercase. |
| `bool` | [`Post`](#post)(`string` _URL, `string``[]` _Values, ref `string` _Reply) |
| `bool` | [`PostAsync`](#postasync)(`string` _URL, `string``[]` _Values, `UploadValuesCompletedEventHandler` _UploadValuesCompletedEventHandler)<br>Send web request to url with POST method and perform callback event when completed. <br>            Values array of parameters must have the form [parameter1],[value1]..[parameterN],[valueN] |
| `void` | [`QuickSort`](#quicksort)(`List`&lt;`object`&gt; _Objects, [`SMOnCompare`](./smcodesystem-SMOnCompare) _CompareMethod, `int` _LeftIndex, `int` _RightIndex) |
| `string` | [`Quote`](#quote-15)(`...`)<br>Returns string included by single quote '...'. |
| `string` | [`Quote2`](#quote2)(`string` _String, `string` _DoubleQuoteTrail)<br>Returns string included by double quote "...". |
| `string` | [`QuoteIdentifier`](#quoteidentifier-12)(`...`)<br>Return database identifier name with type database SQL syntax delimiters. |
| `void` | [`Raise`](#raise-12)(`...`)<br>Set last error and throw exception if specified. |
| `string` | [`ReadIni`](#readini)(`string` _FileName, `string` _Section, `string` _Key, `string` _Default)<br>Return string value of key at section of file INI specified. Return default value if not found. |
| `string` | [`Remove`](#remove)(`string` _String, `char` _CharToRemove)<br>Returns string without specified character. |
| `string` | [`RemoveBase`](#removebase)(`string` _FilePath, `string` _BasePath)<br>Remove from file path, initial base path if found. |
| `bool` | [`RemoveFolder`](#removefolder)(`string` _FolderPath, `int` _FileRetries)<br>Remove directory indicate by dir path and all subdirs (no retries). <br>            Returns true if succeed. |
| `void` | [`Repath`](#repath)()<br>Rebuild application related paths. |
| `string` | [`Replace`](#replace)(`string` _String, `string` _OldString, `string` _NewString, `bool` _IgnoreCase)<br>Returns string replacing all old string occurrences with new string. |
| `string` | [`Replicate`](#replicate)(`string` _String, `int` _Count)<br>Returns a string containing count times given string. |
| `string` | [`RequestId`](#requestid)()<br>Returns a string to use as an identifier in HTTP requests. <br>            The id value changes every 30 seconds. |
| `string` | [`Right`](#right)(`string` _String, `int` _Length)<br>Returns last length characters (from right) of string. |
| `int` | [`Rnd`](#rnd-13)(`...`)<br>Return a random integer greater or equal to 0 and lower or equal to _Value. |
| `int` | [`Rnd100`](#rnd100)(`string` _Key)<br>Returns pseudo random number between 0 and 100 depend on key. |
| `string` | [`RndName`](#rndname)(`int` _Length)<br>Returns a string representing a random name with length chars. |
| `string` | [`RndPassword`](#rndpassword)(`int` _Length)<br>Returns random password of length specified (default=10). |
| `string` | [`RndQuery`](#rndquery)(`long` _TimingSeconds)<br>Return argument for http random query that changes every specified seconds (default 30). |
| `int` | [`Rotor`](#rotor)(`int` _Max, `string` _Key)<br>Return a value between 0 and max depending on key. |
| `double` | [`RoundDouble`](#rounddouble)(`double` _Value, `int` _DecimalsCount)<br>Returns value rounded with decimals count digits. |
| `bool` | [`RunShell`](#runshell)(`string` _FileName, `string` _ArgumentList, `bool` _RunAndWait, `bool` _AsAdministrator)<br>Execute application located in the path fileName, passing argumentList parameters.<br>            If runAndWait is setted to true the program wait the launched application termination.<br>            The function returns true if succeed. |
| `bool` | [`RunShellVerb`](#runshellverb)(`string` _FileName, `string` _ShellVerb, `bool` _RunAndWait, `bool` _AsAdministrator)<br>Open via shell the file specified in fileName path with shellVerb operation.<br>            If runAndWait is setted to true the program wait the launched application termination.<br>            The function returns true if succeed. |
| `bool` | [`SaveCSVSettings`](#savecsvsettings)()<br>Save CSV settings to default application INI file. |
| `bool` | [`SaveFile`](#savefile)(`string` _FileName, `byte``[]` _Bytes, `int` _FileRetries)<br>Save array of bytes content in the file specified retrying for specified times.<br>            Returns true if succeed. |
| `bool` | [`SaveString`](#savestring-12)(`...`)<br>Save text string content in the text file specified retrying for specified times.<br>            Returns true if succeed. |
| `int` | [`Scale`](#scale-12)(`...`)<br>Return value converted from range scale to new range scale. |
| `int` | [`Sign`](#sign-12)(`...`)<br>Returns integer -1 if value is negative, 1 if positive, 0 if zero. |
| `void` | [`Sort`](#sort-12)(`...`) |
| `string` | [`Space`](#space)(`int` _Length)<br>Returns a string containing length spaces. |
| `List`&lt;`string`&gt; | [`Split`](#split-12)(`...`)<br>Return collection of strings splitted from original string <br>            considering separator chars. |
| `List`&lt;`int`&gt; | [`SplitInt`](#splitint)(`string` _String, `string` _Separators)<br>Return collection of integer from string splitted<br>            considering separator chars. |
| `List`&lt;`string`&gt; | [`SplitLines`](#splitlines-12)(`...`)<br>Return collection of strings splitted from original string <br>            considering carriage return. |
| `string` | [`SqlCommandDelete`](#sqlcommanddelete)([`SMDataset`](./smcodesystem-SMDataset) _Dataset)<br>Return string containing SQL parameterized syntax for dataset DS delete command.<br>            Require use of unique IDs. |
| `string` | [`SqlCommandInsert`](#sqlcommandinsert)([`SMDataset`](./smcodesystem-SMDataset) _Dataset)<br>Return string containing SQL parameterized syntax for dataset insert command.<br>            Require use of unique IDs. |
| `string` | [`SqlCommandUpdate`](#sqlcommandupdate)([`SMDataset`](./smcodesystem-SMDataset) _Dataset)<br>Return string containing SQL parameterized syntax for dataset update command.<br>            Require use of unique IDs. |
| `int` | [`SqlExec`](#sqlexec)(`string` _Alias, `string` _SqlStatement, `bool` _ErrorManagement, `bool` _ExecuteScalar)<br>Executes SQL statement passed on database with alias. Is statement start by SELECT<br>            function will return integer value of result of first column of first row <br>            else will return the number of records affected or -1 if not succeed. |
| `string` | [`SqlFields`](#sqlfields)(`string` _FieldList)<br>Return optimized SQL field list, if one of field is * return *. |
| `string` | [`SqlInsert`](#sqlinsert)(`string` _TableName, `string``[]` _FieldValueArray)<br>Return INSERT INTO statement with table and fields and values (with delimiters) passed. |
| `string` | [`SqlInstr`](#sqlinstr)(`string` _SQLExpression, [`SMDatabaseType`](./smcodesystem-SMDatabaseType) _DatabaseType)<br>Return string with SQL expression for INSTR of expr, below database type. |
| `string` | [`SqlIsNull`](#sqlisnull)(`string` _SQLExpression, [`SMDatabaseType`](./smcodesystem-SMDatabaseType) _DatabaseType)<br>Return string with SQL expression for ISNULL, below database type. |
| `string` | [`SqlLower`](#sqllower)(`string` _SQLExpression, [`SMDatabaseType`](./smcodesystem-SMDatabaseType) _DatabaseType)<br>Return string with SQL expression for LOWERCASE, below database type. |
| `string` | [`SqlMacros`](#sqlmacros)(`string` _SQLStatement, [`SMDatabaseType`](./smcodesystem-SMDatabaseType) _DatabaseType)<br>Return string replacing SM SQL Macros with corresponding database SQL statement.<br>            Macros: SM_ISNULL(expr), SM_UPPER(expr), SM_LOWER(expr), SM_TRIM(expr), SM_INSTR(expr,substring),<br>            SM_DATETIME(date), SM_USER(), SM_NOW(). |
| `string` | [`SqlNext`](#sqlnext)([`SMCode`](smcodesystem-SMCode) _SM, `string` _Alias, `string` _TableName, `string` _OrderColumn, `string` _Value, `string` _ResultColumn, `string` _IdColumn, `bool` _ExclusiveDatabase)<br>Return result field value of table first record with field greather than value related to database alias. |
| `string` | [`SqlNotDeleted`](#sqlnotdeleted)(`string` _DeletedColumn, `string` _TableName, `string` _NotDeletedExpr)<br>Return not delete expression by deleted column name. |
| `string` | [`SqlPrior`](#sqlprior)([`SMCode`](smcodesystem-SMCode) _SM, `string` _Alias, `string` _TableName, `string` _OrderColumn, `string` _Value, `string` _ResultColumn, `string` _IdColumn, `bool` _ExclusiveDatabase)<br>Return result field value of table first record with field less than value related to database alias. |
| `string` | [`SqlStoredProcedure`](#sqlstoredprocedure)(`string` _Alias, `string` _StoredProcedure, `object``[]` _Parameters, `bool` _ErrorManagement)<br>Executes SQL stored procedure passed with parameters on database with alias. |
| `string` | [`SqlTable`](#sqltable)(`string` _SqlSelectStatement)<br>Return table name from SQL selection statement. |
| `string` | [`SqlTrim`](#sqltrim)(`string` _SQLExpression, [`SMDatabaseType`](./smcodesystem-SMDatabaseType) _DatabaseType)<br>Return string with SQL expression for TRIM, below database type. |
| `string` | [`SqlUpper`](#sqlupper)(`string` _SQLExpression, [`SMDatabaseType`](./smcodesystem-SMDatabaseType) _DatabaseType)<br>Return string with SQL expression for UPPERCASE, below database type. |
| `string` | [`StackTrace`](#stacktrace)()<br>Get stack trace. |
| `string` | [`SystemUser`](#systemuser)()<br>Returns the name of user currently logged to system. |
| `string` | [`T`](#t)(`string``[]` _Texts, `string``[]` _Values)<br>Return text string with start by current language with format ln:text, replacing<br>            if specified values with format %%i%% where i is value index. If language not found will<br>            be returned first instance. |
| `string` | [`TempFile`](#tempfile)(`string` _Extension)<br>Returns a random temporary file full path with extension. |
| `string` | [`TempIniFile`](#tempinifile)(`string` _FileNameWithoutExtension)<br>Returns a temporary ini file with full path with extension. |
| `string` | [`TestDemo`](#testdemo)(`string` _Prefix, `string` _Suffix)<br>Return test/demo indicator. It is possibile specify prefix and suffix. |
| `int` | [`Threshold`](#threshold)(`int` _Value, `int` _Threshold, `int` _Increment)<br>Returns value applying threshold and increment. |
| `string` | [`Title`](#title)(`string` _Title, `string` _Argument, `string` _Separator, `string` _Prefix, `string` _Suffix)<br>Return application title with argument and test/demo indicator.<br>            It is possibile specify argument separator and test/demo prefix and suffix. |
| `string` | [`ToAddress`](#toaddress)(`string` _Address, `string` _Number, `string` _Zip, `string` _City, `string` _Province)<br>Return parameters combined as address. |
| `bool` | [`ToBool`](#tobool-17)(`...`)<br>Returns true if char is one of following chars '1', '+', 'V', 'T', 'S', 'v', 't', 's'. |
| `Nullable`&lt;`bool`&gt; | [`ToBoolNull`](#toboolnull-12)(`...`)<br>Returns true if string has one of true boolean valid chars or null if empty. |
| `byte``[]` | [`ToBytes`](#tobytes)(`object` _Value)<br>Return bytes array from object or null if not defined. |
| `char` | [`ToChar`](#tochar)(`object` _Value, `char` _Default)<br>Return char representing object value or default value if null. |
| `DateTime` | [`ToDate`](#todate-16)(`...`)<br>Returns datetime value with parameters year, month, day or <br>            if specified also hours, minutes, seconds and milliseconds. |
| `Nullable`&lt;`DateTime`&gt; | [`ToDateNull`](#todatenull-12)(`...`)<br>Return date value or null if equal to min date. |
| `int` | [`ToDays`](#todays)(`DateTime` _FromDate, `DateTime` _ToDate)<br>Return days occurred between dates. |
| `decimal` | [`ToDecimal`](#todecimal-12)(`...`) |
| `double` | [`ToDouble`](#todouble-13)(`...`)<br>Returns double value of number represented in string. Return default value if fail. Same as Val(). |
| `string` | [`ToHM`](#tohm)(`int` _Minutes, `char` _Separator)<br>Convert minutes passed in a string with format HH[separator]MM (default = time separator) |
| `string` | [`ToHex`](#tohex)(`int` _Value, `int` _Digits)<br>Returns hexadecimal string representing integer value with digits. |
| `string` | [`ToHexBytes`](#tohexbytes)(`byte``[]` _Bytes)<br>Return hex dump of bytes. |
| `string` | [`ToHexDump`](#tohexdump)(`string` _String, `string` _Password)<br>Returns hexdump of string coded by password if specified. |
| `string` | [`ToHexMask`](#tohexmask)(`string` _String, `string` _Password)<br>Return string as hex masked, encrypted with password and delimited by { }. |
| `int` | [`ToInt`](#toint-14)(`...`)<br>Returns integer value of number represented in string. Return default value if fail. |
| `Nullable`&lt;`int`&gt; | [`ToIntNull`](#tointnull)(`string` _Value)<br>Return integer value or null if not defined. |
| `long` | [`ToLong`](#tolong-12)(`...`)<br>Returns long integer value of number represented in string. Return default value if fail. |
| `int` | [`ToMinutes`](#tominutes)(`string` _HHMM, `int` _Default)<br>Convert passed string with format HH:MM in minutes or default if empty. |
| `string` | [`ToSortable`](#tosortable-16)(`...`)<br>Return sortable string related to format type. |
| `string` | [`ToStr`](#tostr-116)(`...`)<br>Return string representing integer value. |
| `List`&lt;`string`&gt; | [`ToStrList`](#tostrlist-13)(`...`)<br>Return a list containing all lines of passed string and separated by default carriage-return. |
| `DateTime` | [`ToTime`](#totime-12)(`...`)<br>Return today time value represented in string or minimum value if not valid. |
| `string` | [`ToTimeStr`](#totimestr)(`DateTime` _DateTime, `bool` _IncludeSeconds, `bool` _IncludeSeparators)<br>Returns string representing time with default format. |
| `string` | [`ToValidName`](#tovalidname)(`string` _String, `char` _ReplaceWith)<br>Return string with all chars invalid for name replaced by specified char (undescore by default). |
| `string` | [`TrimL`](#triml-12)(`...`)<br>Returns string without leading spaces. |
| `string` | [`TrimR`](#trimr-12)(`...`)<br>Returns string without ending spaces. |
| `int` | [`Trunc`](#trunc-12)(`...`)<br>Returns integer from double precision value. |
| `char` | [`Type`](#type-12)(`...`)<br>Return value type related to format type (C=chars, N=number, D=Date, B=Boolean, O=Binary object). |
| `bool` | [`UnZipBytes`](#unzipbytes)(`string` _ZipFileName, `string` _EntryName, ref `byte``[]` _Data, `string` _Password, [`SMOnProgress`](./smcodesystem-SMOnProgress) _ZipProgressFunction) |
| `bool` | [`UnZipDir`](#unzipdir)(`string` _ZipFileName, `string` _DirPath, `string` _Password, [`SMOnProgress`](./smcodesystem-SMOnProgress) _ZipProgressFunction)<br>Decompress all files included in zip file to dir path. <br>            Password and zip encryption are user for encryption.<br>            Zip progress function for updating progress bar or other information.<br>            Return true if succeed. |
| `bool` | [`UnZipEntry`](#unzipentry)(`ZipEntry` _ZipEntry, `string` _DirPath, `string` _Password)<br>Extract zip entry in to dir path with password if specified. Return true if succeed. |
| `bool` | [`UnZipFile`](#unzipfile)(`string` _ZipFileName, `string` _EntryName, `string` _DirPath, `string` _Password, [`SMOnProgress`](./smcodesystem-SMOnProgress) _ZipProgressFunction)<br>Decompress entry specified by entry name contained in zip file <br>            to dir path. Password and zip encryption are user for encryption.<br>            Zip progress function for updating progress bar or other information.<br>            Return true if succeed. |
| `bool` | [`UnZipFiles`](#unzipfiles)(`string` _ZipFileName, `List`&lt;`string`&gt; _EntriesName, `string` _DirPath, `string` _PassWord, [`SMOnProgress`](./smcodesystem-SMOnProgress) _ZipProgressFunction) |
| `MemoryStream` | [`UnZipStream`](#unzipstream)(`Stream` _ZipStream, `string` _EntryName, `string` _Password, [`SMOnProgress`](./smcodesystem-SMOnProgress) _ZipProgressFunction)<br>Decompress entry specified by entry name from zip stream <br>            and store it to memory stream. Password and zip encryption are user for encryption<br>            Zip progress function for updating progress bar or other information.<br>            Return true if succeed. |
| `string` | [`Unescape`](#unescape)(`string` _String)<br>Return string unescaping limited special chars. |
| `string` | [`UniqueId`](#uniqueid)()<br>Returns a string representing a new high probability of unicity time related 12 chars id. |
| `DateTime` | [`UniqueIdDate`](#uniqueiddate)(`string` _String)<br>Returns date-time represented by unique id. |
| `string` | [`Unquote`](#unquote)(`string` _String)<br>Returns string removing eventually single quote at extremes. |
| `string` | [`Unquote2`](#unquote2)(`string` _String)<br>Returns string removing eventually double quote at extremes. |
| `string` | [`UnquoteIdentifier`](#unquoteidentifier)(`string` _FieldName)<br>Return field name without database SQL syntax delimiters. |
| `bool` | [`Upload`](#upload)(`string` _RemoteURL, `string` _LocalFile, `UploadProgressChangedEventHandler` _UploadProgressChangedEventHandler)<br>Upload local file content to remote URL on web. Returns true if succeed. |
| `bool` | [`UploadAsync`](#uploadasync)(`string` _RemoteURL, `string` _LocalFile, `UploadProgressChangedEventHandler` _UploadProgressChangedEventHandler, `UploadFileCompletedEventHandler` _UploadFileCompletedEventHandler)<br>Upload localFile content to remote URL on web. Returns true if succeed. |
| `string` | [`Upper`](#upper)(`string` _String)<br>Returns string converted in uppercase. |
| `string` | [`UpperFirst`](#upperfirst)(`string` _String)<br>Returns string with first char converted in uppercase. |
| `double` | [`Val`](#val)(`string` _String)<br>Returns double value of number represented in string. Return 0 if fail. Same as ToDouble(). |
| `bool` | [`Valid`](#valid)(`DateTime` _DateTime)<br>Returns true if date is valid (if not null and between min date value and max date value. |
| `bool` | [`ValidateCIN`](#validatecin)(`string` _CIN, `string` _ABI, `string` _CAB, `string` _CC, `bool` _ValidateIfEmpty)<br>Returns true if the CIN code passed is valid in relation to the ABI, CAB <br>            and current account number parameters passed. If the passed string is empty, <br>            it returns the passed value. |
| `bool` | [`ValidateCodiceFiscale`](#validatecodicefiscale)(`string` _CodiceFiscale, `bool` _ValidateIfEmpty)<br>Returns true if the passed tax code is valid. If the passed string is empty, it returns the passed value. |
| `bool` | [`ValidateEAN13`](#validateean13)(`string` _EanCode)<br>Return true if EAN code is valid (with right checksum). |
| `bool` | [`ValidateIBAN`](#validateiban)(`string` _IBAN, `bool` _ValidateIfEmpty)<br>Returns true if the IBAN code passed is valid. If the passed string is empty, <br>            it returns the passed value. |
| `bool` | [`ValidatePartitaIVA`](#validatepartitaiva)(`string` _PartitaIVA, `bool` _ValidateIfEmpty)<br>Returns true if the VAT number passed is valid. If the passed string is empty, it returns the passed value. |
| `bool` | [`ValidateUniqueId`](#validateuniqueid)(`string` _String)<br>Return true if string passed is a valid unique id. |
| `string` | [`WBtw`](#wbtw)(`string` _String, `string` _NewString, `string` _BeginSubstring, `string` _EndSubstring)<br>Returns string with the part between first substring and second substring replaced by new string. |
| `void` | [`Wait`](#wait)(`double` _Seconds, `bool` _DoEvents)<br>Wait for seconds. |
| `bool` | [`WildCardMatch`](#wildcardmatch)(`string` _String, `string` _WildCard, `bool` _CaseSensitive)<br>Returns if string match with wildcard. Last parameter indicate <br>            if matching will be case sensitive. |
| `string` | [`WildCardToRegEx`](#wildcardtoregex)(`string` _WildCard)<br>Returns regular expression related to wildcard. |
| `bool` | [`WipeTemp`](#wipetemp)()<br>Delete on temp path temporary files matches ~*.* |
| `string` | [`Wrap`](#wrap)(`string` _Text, `int` _CharWidth, `bool` _FlatString)<br>Return text wrapped in lines with char width.<br>            If flat string is true, all CR will be removed. |
| `bool` | [`WriteIni`](#writeini)(`string` _FileName, `string` _Section, `string` _Key, `string` _Value)<br>Write and save string value of key at section of file INI specified. Return true if succeed. |
| `int` | [`YearFit`](#yearfit)(`int` _Year)<br>Returns year with 2 digit to 4 fitted to next 30 years or 70 previous year. |
| `string` | [`Zeroes`](#zeroes-12)(`...`)<br>Returns a string with length characters, representing integer value leaded by zeroes. |
| `bool` | [`ZipBytes`](#zipbytes)(`string` _ZipFileName, `string` _EntryName, `byte``[]` _Data, `string` _PassWord, [`SMOnProgress`](./smcodesystem-SMOnProgress) _ZipProgressFunction, [`SMZipEncryption`](./smcodesystem-SMZipEncryption) _ZipEncryption)<br>Compress data in byte arras as entry in to zip file. <br>            Password and zip encryption are user for encryption.<br>            Zip progress function for updating progress bar or other information.<br>            Return true if succeed. |
| `bool` | [`ZipDir`](#zipdir)(`string` _ZipFileName, `string` _DirPath, `string` _Password, [`SMOnProgress`](./smcodesystem-SMOnProgress) _ZipProgressFunction, [`SMZipEncryption`](./smcodesystem-SMZipEncryption) _ZipEncryption)<br>Compress all files included in dirPath to zip file. <br>            Password and zip encryption are user for encryption.<br>            Zip progress function for updating progress bar or other information.<br>            Return true if succeed. |
| `void` | [`ZipErrorClear`](#ziperrorclear)(`ZipFile` _ZipFile)<br>Clear internal zip error variables. |
| `void` | [`ZipErrorHandler`](#ziperrorhandler)(`object` _Sender, `ZipErrorEventArgs` _EventArgs)<br>Internal zip error handler. |
| `bool` | [`ZipFile`](#zipfile)(`string` _ZipFileName, `string` _FilePath, `string` _Password, [`SMOnProgress`](./smcodesystem-SMOnProgress) _ZipProgressFunction, [`SMZipEncryption`](./smcodesystem-SMZipEncryption) _ZipEncryption)<br>Compress file specified by file path to zip file. <br>            Password and zip encryption are user for encryption.<br>            Zip progress function for updating progress bar or other information.<br>            Return true if succeed. |
| `bool` | [`ZipFiles`](#zipfiles)(`string` _ZipFileName, `IEnumerable`&lt;`string`&gt; _FilesPathCollection, `string` _Password, [`SMOnProgress`](./smcodesystem-SMOnProgress) _ZipProgressFunction, [`SMZipEncryption`](./smcodesystem-SMZipEncryption) _ZipEncryption) |

#### Public Static methods
| Returns | Name |
| --- | --- |
| [`SMCode`](smcodesystem-SMCode) | [`CurrentOrNew`](#currentornew)([`SMCode`](smcodesystem-SMCode) _SM, `string``[]` _Arguments, `string` _OEM, `string` _InternalPassword, `string` _ApplicationPath)<br>Return current instance of SMApplication or new if not found. |
