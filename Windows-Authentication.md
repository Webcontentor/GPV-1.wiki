This mode of GPV authentication allows for private access to a GPV instance using Windows logins.  Users who successfully authenticate are given the _private_ role by default if a specific role is not assigned to them in the [GPVUser](GPVUser) table.  If desired, you can further restrict access by modifying the permissions on the system directory containing the GPV instance.  Note that Windows groups are not mapped to roles in the GPV.

### IIS Virtual Directory Settings
Bring up the property page for the virtual directory containing your GPV instance and select the following settings:
* In Directory Security > Authentication and Access Control > Edit...
 * uncheck Enable Anonymous Access
 * check Integrated Windows Authentication
* In Directory Security > Secure Communications > Edit...
 * check Require Secure Channel (SSL) - the GPV will have to be accessed using the HTTPS protocol

### Web.config Settings
* Make sure _FormsAuthenticationMode_ in &lt;appSettings&gt; is empty or commented out.
* Uncomment all sections in &lt;system.web&gt; labeled _Windows Authentication_.  These include:
 * &lt;authentication mode="Windows"&gt;
 * &lt;authorization&gt; denying access to anonymous users

### Administrative Login
Be sure to configure your Windows login in [GPVUser](GPVUser) with the _admin_ role so that you can access the administrative tools.
