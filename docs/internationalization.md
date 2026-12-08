# Internationalization (i18n)

## 🎯 Purpose

This guide explains how to use translated messages in LinID Identity Manager and its plugins.

---

## 🧩 The `I18nMessage` Class

An `I18nMessage` is a translation key with optional parameters. It is translated by the `I18nService` of LinID
Identity Manager.

### Basic Usage

```java
I18nMessage message = I18nMessage.of("myplugin.error.missing.field");
```

### With Context Parameters

```java
I18nMessage message = I18nMessage.of("myplugin.error.invalid.email", Map.of("field", "email"));
```

Parameters are written between braces in the translations:

```json
{
  "myplugin.error.invalid.email": "The field {field} is not a valid email address."
}
```

---

## 🧰 The `I18nService` Contract

`I18nService` is implemented by LinID Identity Manager. A plugin can inject it to:

| Method                           | Purpose                                            |
|----------------------------------|----------------------------------------------------|
| `getLanguages()`                 | List the available languages                       |
| `getTranslations(language)`      | Get all the translations of a language             |
| `translate(message)`             | Translate a message in English                     |
| `translate(language, message)`   | Translate a message in the given language          |

---

## 📂 Where to Define Plugin Translations

A plugin puts its translations in an `i18n` folder at the root of its jar, one file per language:

```
src/main/resources/i18n/en.json
src/main/resources/i18n/fr.json
```

LinID Identity Manager reads these files from the jars of the directory given by `PLUGIN_LOADER_PATH`, and merges them
with:

* its own translations;
* the external translations of the directory given by `I18N_EXTERNAL_PATH`.

The merge order is set by `I18N_MERGE_ORDER` (default: `plugin,external,internal`): when a key exists in several
sources, the last source wins. With the default order, a plugin can therefore not replace a translation of LinID
Identity Manager.

> ⚠️ All keys **must be prefixed with the plugin name** to avoid conflicts with other plugins and with LinID Identity
> Manager.

---

## 🛠 Tips

* Always provide meaningful keys and parameter names.
* Group your messages logically (e.g., `myplugin.error.*`, `myplugin.info.*`).
* Document the expected keys and parameters in the plugin documentation.
