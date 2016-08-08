Available methods in version 1.3.1 (all available from shared class 'Utils') :

## Utils.cs
### GetValueDescriptionEnumerable<T>()

### PreserveStackTrace()

### GetVersion()

### GetUtilsVersion()

## AddressUtils.cs
### FormatAddress()
Format Polish address from raw city, street etc. to one string.

Example: 

FormatAddress("Warszawa", "00-000", "Warszawa", "Testowa", "12") => "ul. Testowa 12, 00-000 Warszawa"

FormatAddress("Testowo", "00-000", "Warszawa", "Testowa", "12") => "ul. Testowa 12, Testowo, 00-000 Warszawa"

FormatAddress("Warszawa", "00-000", "Warszawa", null, "12") => "Warszawa 12, 00-000 Warszawa"

### FormatPostalCode()
Format Polish postal code and returns in XX-XXX format.

## HashUtils.cs
### Sha1()
### Md5()
## NipUtils.cs
### ValidateNip()
### FormatNip()
## RegExUtils.cs
### VerifyRegexPattern()
### RemoveNonNumbers()
### RemoveNonAplhaNumbers()
### RemoveNonAplha()
### RemoveRegexPattern()
## RegonUtils.cs
### ValidateRegon()
### Regon9To14()
## StringUtils.cs
### IsNullOrEmpty()
### SplitWithCheckSeparator()
