# LinID Identity Manager Core Lib (`linid-im-api-corelib`)

## 🚀 Overview

**`linid-im-api-corelib`** is the Java library used to write plugins for
[LinID Identity Manager](https://github.com/linagora/linid-identity-manager).

It contains the code shared by LinID Identity Manager and its plugins, so that a plugin behaves like the rest of the
API: same errors, same translations, same contracts.

## 🧩 Plugin Types

LinID Identity Manager supports two types of backend plugins:

| Type              | Purpose                                                                                                   |
|-------------------|-----------------------------------------------------------------------------------------------------------|
| **SSO plugin**    | Sends the SSO configuration stored by LinID (general settings, applications, technical accounts) to an SSO, such as LemonLDAP::NG. One SSO plugin is selected by configuration. |
| **Client plugin** | Adds client-specific features to the API: Spring controllers, services and repositories, using the client database schema. |

> 🚧 The plugin system is under development: see [docs/plugins.md](docs/plugins.md) for what is available today.

## 📦 Content

| Package                                         | Content                                                                         |
|-------------------------------------------------|---------------------------------------------------------------------------------|
| `io.github.linagora.linid.im.corelib.exception` | `ApiException`: an exception carrying an HTTP status code and a translated error |
| `io.github.linagora.linid.im.corelib.i18n`      | `I18nMessage` (translation key and parameters) and the `I18nService` contract   |

The implementations (translation service, HTTP error handler, plugin loading) are part of LinID Identity Manager, not
of this library.

## ⚡ Usage

Add the library to the plugin with the `provided` scope: LinID Identity Manager already ships it at runtime.

```xml
<dependency>
  <groupId>io.github.linagora.linid.im</groupId>
  <artifactId>linid-im-api-corelib</artifactId>
  <version>${linid-im-api-corelib.version}</version>
  <scope>provided</scope>
</dependency>
```

Use the version of the library that LinID Identity Manager uses: it is declared in its `api/pom.xml`.

## 📚 Documentation

* [🔌 Plugins](docs/plugins.md)
* [❗ Error management](docs/error-management.md)
* [🌍 Internationalization](docs/internationalization.md)

## 🧪 Project Status

🚧 This project is under active development, in version `0.x`: its API may change between minor versions.

## 🤝 Contributing

Contributions are welcome. Please refer to the [CONTRIBUTING](CONTRIBUTING.md) file for guidelines.

## 📜 License

This project is licensed under the **GNU Affero General Public License v3.0**, with the additional terms described in
[COPYRIGHT](COPYRIGHT).
