Credentials Manager
===================

The Credentials Manager manages so-called Credentials objects.
A Credentials object is used for the individual configuration of a remote connector.
In addition to the regular Credentials Manager, there is a Credentials Service, which is used in the remote connectors.
This is a simple RESTful client/server application that allows Credentials objects to be used across servers.

A Credentials object consists of

    a token,

    a customer center ID,

    and a list of settings, access data, etc., for a specific (remote) connector.

The token is used for authenticating the Wawi with the connector.