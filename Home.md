# Sonar TSQL plugin #
## Description ##
Currently plug-in supports:

- 14 code analysis rules by Microsoft. Details can be found at [https://msdn.microsoft.com/en-us/library/dd172133(v=vs.100).aspx](https://msdn.microsoft.com/en-us/library/dd172133(v=vs.100).aspx "https://msdn.microsoft.com/en-us/library/dd172133(v=vs.100).aspx").
- 120 code analysis rules by SQL Code Guard tool. Details can be found at [http://sqlcodeguard.com/index-database-issues.html](http://sqlcodeguard.com/index-database-issues.html "http://sqlcodeguard.com/index-database-issues.html")
- Experimental keyword highlighting and copy/paste detectiong using T-SQL grammar from (https://github.com/antlr/grammars-v4/tree/master/tsql)
- Custom plugin rules to detect the following issues. Their detection can be disabled by sonar.tsql.skip.custom.rules setting. You can find more details at [[Plugin rules]]:

   * C001 - WAITFOR is used
   * C002 - SELECT * is used
   * C003 - INSERT statement without columns listed
   * C004 - ORDER BY clause contains positional references
   * C005 - EXECUTE/EXEC for dynamic query is used
   * C007 - NOLOCK hint used
   * C009 - Non-sargable statement used
   * C010 - Defined primary key is not using recommended naming convention
   * C011 - Defined foreign key is not using recommended naming convention

- Support for adding your custom rules defined in xml format. See [[Custom rules]] section for more details.


