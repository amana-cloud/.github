<p align="center">
  <img src="amana.svg" width="96" height="96" alt="Amana logo">
</p>

<h2 align="center">Amana</h2>

Mail, shared calendars, contacts and team chat for organizations that host their own mail.
People sign in with the organization's identity provider, issuerd or Keycloak.

> **In development, not ready for production.** Interfaces, configuration and stored data may
> still change without notice. Try it, read it, report what you find.

### What's inside

- **Mail**: a web app that speaks JMAP to a Stalwart mail server, with shared mailboxes and
  antivirus scanning of every message.
- **Calendars and contacts**: shared calendars and address books for the whole organization.
- **Chat**: Timu, with channels, threads, attachments and calls.
- **Mobile**: an Expo client for Android, iOS and the web.
- **Administration**: mailboxes and access provisioned from the identity directory.

### Get started

The [amana](https://github.com/amana-cloud/amana) repository holds everything: the
[README](https://github.com/amana-cloud/amana#readme) runs the whole stack locally with Docker
Compose, and the [documentation](https://github.com/amana-cloud/amana/tree/main/docs) covers the
architecture, security, configuration and administration.

### Contribute

Read the [contributing guide](https://github.com/amana-cloud/amana/blob/main/CONTRIBUTING.md).
To report a vulnerability, follow the
[security policy](https://github.com/amana-cloud/amana/blob/main/SECURITY.md) rather than
opening a public issue.

Amana is released under the [MIT License](https://github.com/amana-cloud/amana/blob/main/LICENSE).
