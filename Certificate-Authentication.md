This GPV authentication mode identifies authenticated users based on client certificates. 

### IIS Virtual Directory Settings
Bring up the property page for the virtual directory containing your GPV instance and select the following settings:
* In Directory Security > Authentication and Access Control > Edit...
 * check Enable Anonymous Access
 * uncheck Integrated Windows Authentication
* In Directory Security > Secure Communications > Edit...
 * check Require Secure Channel (SSL) - the GPV will have to be accessed using the HTTPS protocol

### Web.config Settings
* Set _FormsAuthenticationMode_ in &lt;appSettings&gt; to "certificate".
* By default the entire Subject entry in the certificate will considered the user name. If you want to use a particular field in the Subject entry as the user name, set _CertificateUserField_ to the name of that field.  Commonly this would be the CN (canonical name) or E (email) field.
* Uncomment all sections in &lt;system.web&gt; labeled _Certificate Authentication_.  These include:
 * &lt;authentication mode="Forms"&gt; with no user credentials
 * &lt;authorization&gt; denying access to anonymous users

### Administrative Login
Be sure to configure the user name from your certificate in [GPVUser](GPVUser) with the _admin_ role so that you can access the administrative tools.
