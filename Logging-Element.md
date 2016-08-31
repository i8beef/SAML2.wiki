The \<logging\> element provides a method for specifying an alternative logging implementation for the SAML2 library. Custom implementations can be easily written for any logging library, such as [SAML2.Logging.Log4Net](http://sam2log4net.codeplex.com) or [SAML2.Logging.CommonLogging](http://sam2commonlogging.codeplex.com). The default logging provider is the NoLogging provider which does not actually log anything.

Below is an example, using the [SAML2.Logging.Log4Net](http://sam2log4net.codeplex.com) logging provider:

    <saml2>
        ...
        <logging loggingFactory="SAML2.Logging.Log4Net.Log4NetLoggerFactory, SAML2.Logging.Log4Net" />
    </saml2>

See related projects for links to known logging provider implementations.