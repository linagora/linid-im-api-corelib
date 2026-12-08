# Plugins

## 🎯 Purpose

This guide explains the plugin types of LinID Identity Manager, what is available today, and how to start a plugin
with `linid-im-api-corelib`.

---

## 🧩 Plugin Types

### 🔐 SSO Plugin

LinID Identity Manager stores the whole SSO configuration in its own database, in a generic format:

* the general settings of the SSO;
* the SSO configuration of each application;
* the technical accounts of each application.

An SSO plugin does not store anything. It receives this configuration from LinID Identity Manager and sends it to its
SSO, through the SSO API: for example, the LemonLDAP::NG plugin calls the LemonLDAP::NG Manager API.

* Only one SSO plugin is active: it is selected in the LinID Identity Manager configuration.
* The contract that an SSO plugin implements will be part of this library.

> 🚧 The SSO contract is not available yet. The first SSO plugin will target LemonLDAP::NG.

### 🧱 Client Plugin

A client plugin adds client-specific features to the LinID Identity Manager API, without rebuilding it:

* Spring controllers, services and repositories;
* access to the client database schema, whose Flyway migrations are separate from those of LinID Identity Manager.

The endpoints of a client plugin are served under a dedicated path prefix, so that they cannot replace an endpoint of
LinID Identity Manager.

> 🚧 Loading the code of client plugins is not available yet.

---

## ✅ Available Today

LinID Identity Manager reads the jars of the directory given by `PLUGIN_LOADER_PATH`:

```bash
export PLUGIN_LOADER_PATH=/path/to/plugins
```

Today, it only loads their translations: see [internationalization.md](./internationalization.md).

---

## 🛠️ Start a Plugin

### Maven Project

A plugin is a plain jar (not a Spring Boot executable jar). The libraries already provided by LinID Identity Manager
use the `provided` scope:

```xml
<dependencies>
  <dependency>
    <groupId>io.github.linagora.linid.im</groupId>
    <artifactId>linid-im-api-corelib</artifactId>
    <version>${linid-im-api-corelib.version}</version>
    <scope>provided</scope>
  </dependency>
</dependencies>
```

Use the same versions as LinID Identity Manager (this library, Spring Boot, Java), as declared in its `api/pom.xml`.

### Project Structure

```
my-plugin/
├── pom.xml
└── src/main/
    ├── java/                 # plugin code
    └── resources/
        └── i18n/
            ├── en.json       # translations, see internationalization.md
            └── fr.json
```

### Errors and Translations

* Report errors with `ApiException`: see [error-management.md](./error-management.md).
* Prefix all translation keys with the plugin name: see [internationalization.md](./internationalization.md).
