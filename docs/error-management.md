# Error Management (`ApiException`)

## 🎯 Purpose

`ApiException` is the standard way to report an error from LinID Identity Manager or one of its plugins. It combines:

* an HTTP status code (e.g., `400`, `404`, `500`);
* an internationalized message (`I18nMessage`);
* optional details added to the HTTP response;
* a flag to control whether the error is logged.

---

## 🧱 The `ApiException` Class

`ApiException` extends `RuntimeException` and includes:

* an HTTP status code (`statusCode`);
* a translated message (`I18nMessage`);
* optional error `details` (`Map<String, Object>`);
* a `needToBeLogged` flag (default is `true`).

### Common Constructors

```java
throw new ApiException(400, I18nMessage.of("myplugin.error.invalid.parameter"));
```

```java
throw new ApiException(
    500,
    I18nMessage.of("myplugin.error.missing.option", Map.of("option", "pattern")));
```

```java
throw new ApiException(
    404,
    I18nMessage.of("myplugin.error.not.found", Map.of("id", id)),
    false);
```

---

## 🧾 HTTP Error Response Format

LinID Identity Manager catches every `ApiException` and turns it into an HTTP response with the given status code:

* `error` is the message translated in English;
* `errorKey` and `errorContext` let the frontend translate the message in the language of the user;
* the `details` entries are added at the root of the body.

### Example JSON Response

```json
{
  "error": "The 'pattern' option is missing",
  "errorKey": "myplugin.error.missing.option",
  "errorContext": {
    "option": "pattern"
  },
  "status": 500,
  "timestamp": 1765190400000
}
```

---

## 🧠 Best Practices

### Always Use Translation Keys

Use `I18nMessage.of(...)` with keys that exist in the translation files.
See [internationalization.md](./internationalization.md) for more information.

### Add Useful Details

The `details` map adds technical or business context to the error response.

```java
throw new ApiException(
    500,
    I18nMessage.of("myplugin.error.missing.option", Map.of("option", "pattern")),
    Map.of("additionalData", "test"));
```

### Customize Logging Behavior

By default, all exceptions are logged. To avoid logging expected errors (e.g., user input errors), set
`needToBeLogged` to `false`.

---

## ✅ Summary

| Field            | Description                                        |
|------------------|----------------------------------------------------|
| `statusCode`     | The HTTP status code returned                      |
| `I18nMessage`    | Translation key and dynamic context                |
| `details`        | Additional structured context                      |
| `needToBeLogged` | Controls whether the error is logged automatically |
