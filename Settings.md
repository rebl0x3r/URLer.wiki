<p align="center">[[https://i.imgur.com/0QrapcK.png]]</p>

## Settings

  The settings part is very simple. 
  
  Let's begin from the `Boolean` settings down to `Strings`.

## Where Do I Find The Settings ?

  You find the settings on `url.py` from line `42` - `64`.
  Please do not edit the other lines.

## Booleans

  In the boolean section we use either `1` or `0`. As you may know, 1 means enable and 0 disabled.

  `all_strings`
  > The all strings setting is used for generating uppercase, lowercase, digits, -, _ and . characters.

  `check_count`
  > The check count checks the value of given string length with the `max_count` setting(max count is the maximum length of string).

  `digits`
  > Will generate digits on `random_strings` function.

  `enable_www`
  > If you generate URLs, they came in blank format (_google.com_), this setting will add a www at the beginning.

  `enable_ddns`
  > Many people are using [no-ip](https://no-ip.com) as DNS service, the setting adds a "_ddns.net_" at the end.

  `save_url`
  > Save results like generated, live or dead and shorten URLs.

  `save_words`
  > Save generated words.

  `use_https`
  > Adds _https://_ at the beginning of an URL.

  `use_trick`
  > This _trick_ is swapping the first and last character of generated url. 
  >  
  > <ins>Enabled:</ins>
  > https://www.r4f3-serves.ddns.net
  >
  > <ins>Disabled:</ins>
  > https://www.34fr-server.ddns.net

  `remove_quote`
  > Remove quotes from URLs and strings.
  
## Integers
  
  `bl_count`
  > The bl(_blacklist_) count is the count of changing letters to number. 
  >
  > Example : `1` is _p4ypal_, `2` is _p4p4l_.

  `max_count`
  > Max string length of generated characters.

## Strings

  `words_file`
  > Result file from generated words.
  
  `output_file`
  > Result file from generated URLs.
  
  `path`
  > Result path.
 
  `leet_mode`
  > Mode of leet. Leet is changing characters to numbers.
  > 
  > <ins>normal:</ins>
  >  
  > `a`,`e`,`i`,`o`,`u` to `4`,`3`,`1`,`0`,`v`
  >
  > <ins>extreme:</ins>
  > 
  > `normal` + `s`,`t`,`u` to `5`,`1`,`v`

  This are all settings.