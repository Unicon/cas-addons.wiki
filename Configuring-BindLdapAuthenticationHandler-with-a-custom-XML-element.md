Since version `1.6` there is a custom element in cas-addons XML schema for configuring CAS' `BindLdapAuthenticationHandler` beans. As always, it adds domain specific view to the bean configuration element, as well as simplifies the configuration by consolidating 2 bean definitions (`LdapContextSource` and `BindLdapAuthenticationHandler`) under one compact configuration element with sensible default values.

A minimal bean definition which produces an instance of `BindLdapAuthenticationHandler` looks like this:

```xml

```