# Config
You can configure some parts of MailPie yourself or just use the defaults. If you want to change e.g. the IMAP Port there are two possible ways:
- A config file
- CLI arguments (flags)

## Config file
On the first start of MailPie, it will create a config file with the default values. By default, the config path is `~/.config/mailpie.yml`. You can change the config path by executing mailpie with `./mailpie -config /your/preferred/config/path`. Currently config files are all or nothing. If no file at this location exists, MailPie will create one. If there is an empty file with this name, MailPie will not override it.

### Docker
In the Docker image, the default config path is `/root/mailpie.yml`

## Flags
Everything you can configure within the config file, you can also configure with flags. Flags always have a higher priority than the config file.

### Flag Syntax
All MailPie flags begin with a single `-`. There are value flags and bool flags. A value flag always expects a subsequent value (`-flag value`). Bool flags are either set or not set.

## Configurations

<table>
 <thead>
  <tr>
   <th>Config</th>
   <th>Flag</th>
   <th>Description</th>
   <th>Default</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <td>-</td>
   <td>-config &lt;path&gt;</td>
   <td>Define the config path</td>
   <td>$HOME/.config/mailpie.yml</td>
  </tr>
  <tr>
   <td>disable_http</td>
   <td>-disableHttp</td>
   <td>Disables the SPA service</td>
   <td>false</td>
  </tr>
  <tr>
   <td>disable_imap</td>
   <td>-disableImap</td>
   <td>Disables the IMAP service</td>
   <td>false</td>
  </tr>
  <tr>
   <td>disable_smtp</td>
   <td>-disableSmtp</td>
   <td>Disable the SMTP service</td>
   <td>false</td>
  </tr>
  <tr>
   <td>networkconfigs:http:host</td>
   <td>-httpHost &lt;host&gt;</td>
   <td>Set the host the HTTP server should listen on</td>
   <td>0.0.0.0</td>
  </tr>
  <tr>
   <td>networkconfigs:http:port</td>
   <td>-httpPort &lt;port&gt;</td>
   <td>Set the port the HTTP server should listen on</td>
   <td>8000</td>
  </tr>
  <tr>
   <td>networkconfigs:imap:host</td>
   <td>-imapHost &lt;host&gt;</td>
   <td>Set the host the IMAP server should listen on</td>
   <td>0.0.0.0</td>
  </tr>
  <tr>
   <td>networkconfigs:imap:port</td>
   <td>-imapPort &lt;port&gt;</td>
   <td>Set the port the IMAP server should listen on</td>
   <td>1143</td>
  </tr>
  <tr>
   <td>networkconfigs:smtp:host</td>
   <td>-smtpHost &lt;host&gt;</td>
   <td>Set the host the SMTP server should listen on</td>
   <td>0.0.0.0</td>
  </tr>
  <tr>
   <td>networkconfigs:smtp:port</td>
   <td>-smtpPort &lt;port&gt;</td>
   <td>Set the port the SMTP server should listen on</td>
   <td>1025</td>
  </tr>
  <tr>
   <td>log_level</td>
   <td>-logLevel &lt;level&gt;</td>
   <td><pre>Possible log leves are:
        0 - Panic
        1 - Fatal
        2 - Error
        3 - Warn
        4 - Info
        5 - Debug
        6 - Trace</pre>
   <td>3</td>
  </tr>

 </tbody>
</table>