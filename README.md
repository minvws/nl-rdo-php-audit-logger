# PHP Audit Logger (minvws/audit-logger)

This package provides a generic logging service for the RDO platform. It allows to easily log events to the database,
syslog or other destinations.

Log events can be logged with or without PII data. PII data is data that can be used to identify a person. Depending on
the logging destination, it can send the PII data or not.

Data can be automatically encrypted with a public/private keypair so that logging can be written, but not directly
read.

This package is a generic module that isn't directly coupled to a framework, however, there are other packages that
provide a framework specific implementation (see [Usage in other frameworks](#usage-in-other-frameworks)).

## Installation

### Requirements

- PHP ^8.3
- PHP extension `sodium`
- `psr/log` ^3.0, `symfony/http-foundation` ^6.0 | ^7.0 | ^8.0 and `nesbot/carbon` ^2.70 | ^3.0 (installed
  automatically)
- Composer

### Install

You can install the package via the composer package manager:

```bash
composer require minvws/audit-logger
```

## Configuration

### Loggers

The `MinVWS\AuditLogger\AuditLogger` service sends each event to one or more logger destinations. The package
contains the following loggers:

- `MinVWS\AuditLogger\Loggers\PsrLogger`: with the PSR logger you can log through any PSR compatible logger. This
  makes it easy to log to any destination like syslog, or monolog.
- `MinVWS\AuditLogger\Loggers\FileLogger`: appends each event as a line to a file.

Both loggers accept an `EncryptionHandler` and a `logPiiData` flag that determines whether the PII data of an event
is included.

### Encryption

Audit lines can optionally be encrypted so they can only be read by the application that has the private key. The
`MinVWS\AuditLogger\Handlers\EncryptionHandler` takes an enabled flag, a base64-encoded public key and a
base64-encoded private key.

To generate a new keypair, use the following code:

```php
$kp = sodium_crypto_box_keypair();
$pubkey = sodium_crypto_box_publickey($kp);
$privkey = sodium_crypto_box_secretkey($kp);

echo "Public key: " . base64_encode($pubkey) . "\n";
echo "Private key: " . base64_encode($privkey) . "\n";
```

### Logging full request

The option `log_full_request` (offered by the framework specific packages) can be used to log the full HTTP request.
Any sensitive information like passwords, tokens etc should be stripped from the request. However, there is no
guarantee that all sensitive information will be stripped if the naming is different.

However, this configuration option is NOT implemented in this package. You MUST call `logFullRequest(true)` on the
event in order to log the full request.

## Usage

Create an `AuditLogger` with the loggers you want to use, and call its `log()` method with an event:

```php
use MinVWS\AuditLogger\AuditLogger;
use MinVWS\AuditLogger\Events\Logging\UserLoginLogEvent;
use MinVWS\AuditLogger\Handlers\EncryptionHandler;
use MinVWS\AuditLogger\Loggers\PsrLogger;

$encryptionHandler = new EncryptionHandler(true, $publicKey, $privateKey);

$logger = new AuditLogger([
    new PsrLogger($encryptionHandler, $psrLogger, logPiiData: false),
]);

$logger->log((new UserLoginLogEvent())
    ->asExecute()
    ->withActor($user)
    ->withData(['foo' => 'bar'])
    ->withPiiData(['bar' => 'baz'])
    ->withFailed(true, 'invalid login')
);
```

To create an event, you can use the fluent interface to create the event. Two elements are always required: the action
code and the actor.

The action code is a string that describes the action that was performed. This could be 'create', 'delete', 'update',
'read' or 'execute'. These are defined with the `->asCreate()`, `->asDelete()`, `->asUpdate()`, `->asRead()` and
`->asExecute()` methods.

Next, we need to define the actor that performed the action. This can be a user, a client or a system. This is done
with the `->withActor()` method. It will need a user that implements the `MinVWS\AuditLogger\Contracts\LoggableUser`
interface.

The event can have some additional fields:

- `->withTarget()` can be used to define the target of the action. This can be a user, a client or a system. This can
  be empty if the actor and target are the same, but different when an actor performs an action onto a target (for
  instance, an admin (actor) creates a regular user (target)).
- `->withData()` can be used to add additional data to the event. This can be any data that is relevant to the event.
- `->withPiiData()` can be used to add PII data to the event. This can be any data that is relevant to the event and
  contains PII data. Depending on the logging configuration, this data might or might not be sent to a logger
  destination.
- `->withFailed()` can be used to mark the event as failed. This will add the `failed` field to the event and set it to
  `true`. The second parameter can be used to add a reason for the failure.
- `->withSource()` can be used to add a source to the event. This can be any string that describes the source of the
  event. It's often nothing more than the name of the application (`->withSource(config('app.name'))`).
- `->withEventCode()` can be used to add an event code to the event. This can be any string that describes the event.
  Often it's already defined by the event class, but it can be overridden.
- `->withAllowedAdminView()` can be used to set the `allowed_admin_view` field of the event.
- `->logFullRequest(true)` can be used to log the full HTTP request. The fields `_token`, `token`, `code`,
  `password` and `secret` are replaced with `***`.

### Events

Each event has a unique event code. This code is used to identify the event and can be used to filter events in your
logs. For RabbitMQ logging, each event will have a unique routing key that can be used to route events to different
queues. All event classes are in the `MinVWS\AuditLogger\Events\Logging` namespace.

| Class                            | Event code | Routing key                  | Description                     |
| -------------------------------- | ---------- | ---------------------------- | ------------------------------- |
| DeclarationLogEvent              | 080001     | declaration                  | Declaration event               |
| FileUploadLogEvent               | 080001     | file_upload                  | File upload                     |
| LogAccessLogEvent                | 080002     | log_access                   | Accessing logs                  |
| VerificationCodeDisabledLogEvent | 080003     | verification_code_disabled   | Disabled verification code      |
| RegistrationLogEvent             | 080004     | registration                 | Registration event              |
| AccountChangeLogEvent            | 090001     | account_change               | Generic user account changes    |
| UserCreatedLogEvent              | 090002     | user_created                 | Created new user                |
| ResetCredentialsLogEvent         | 090003     | reset_credentials            | Reset user credentials          |
| ActivateAccountLogEvent          | 090004     | activate_account             | Activate account                |
| AdminPasswordResetLogEvent       | 090005     | admin_password_reset         | Admin password reset            |
| AmpUploadEvent                   | 090006     | amp_upload                   | AMP upload                      |
| OrganisationCreatedLogEvent      | 090012     | organisation_created         | Created new organisation        |
| OrganisationChangeLogEvent       | 090013     | organisation_changed         | Updated organisation (name)     |
| AccountChangeLogEvent[^1]        | 900101     | account_change               | Changed user data               |
| AccountChangeLogEvent            | 900102     | account_change               | Changed roles                   |
| AccountChangeLogEvent            | 900103     | account_change               | Changed timeslot                |
| AccountChangeLogEvent            | 900104     | account_change               | Changed active enabled/disabled |
| AccountChangeLogEvent            | 900105     | account_change               | Reset credentials               |
| AccountChangeLogEvent            | 900201     | account_change               | Changed kvtb user data          |
| AccountChangeLogEvent            | 900202     | account_change               | Changed kvtb roles              |
| AccountChangeLogEvent            | 900203     | account_change               | Reset kvtb credentials          |
| UserLoginLogEvent                | 091111     | user_login                   | User login                      |
| UserLogoutLogEvent               | 092222     | user_logout                  | User logout                     |
| UserLoginTwoFactorFailedEvent    | 093333     | user_login_two_factor_failed | User login 2fa failed           |

[^1]: This event is used for all account changes. The event code is used to identify the type of change. Set this
    with the `->withEventCode()` method.

### Creating custom events

Creating a custom event is easy. You can create a new class that extends the `GeneralLogEvent` class.

```php
use MinVWS\AuditLogger\Events\Logging\GeneralLogEvent;

class MyCustomEvent extends GeneralLogEvent
{
    public const EVENT_CODE = '991414';
    public const EVENT_KEY = 'my_custom_event';
}
```

### Usage in other frameworks

This package is framework agnostic. However, there are other packages that provide a framework specific
implementation:

- Laravel: [minvws/nl-rdo-laravel-logging](https://github.com/minvws/nl-rdo-laravel-logging)
- Symfony: [minvws/nl-rdo-php-audit-logger-bundle](https://github.com/minvws/nl-rdo-php-audit-logger-bundle)

## Development

The following composer scripts are available:

| Command                          | Description                                          |
| -------------------------------- | ---------------------------------------------------- |
| `composer lint`                  | Lint PHP files                                       |
| `composer checkstyle`            | Check code style using PHP_CodeSniffer               |
| `composer fixstyle`              | Fix code style using PHP_CodeSniffer                 |
| `composer checktype`             | Check code types using PHPStan                       |
| `composer update-type-baseline`  | Update the PHPStan baseline                          |
| `composer test`                  | Run PHPUnit tests                                    |
| `composer test-report`           | Run PHPUnit tests with coverage report               |
| `composer update-test-snapshots` | Update PHPUnit snapshots                             |
| `composer checkall`              | Run all checks: lint, checkstyle, checktype and test |

## Contributing

If you encounter any issues or have suggestions for improvements, please open an issue or submit a pull request on the
[GitHub repository](https://github.com/minvws/nl-rdo-php-audit-logger). For non-trivial changes, we recommend opening an issue first so
we can discuss your planned changes. This increases the chance that your pull request will be accepted.

## License

This repository is released under the EUPL-1.2 license. See [LICENSE](./LICENSE) for details.

This repository follows the [REUSE Specification](https://reuse.software/spec-3.3/).
See [REUSE.toml](./REUSE.toml) for details.

## Part of iCore

This package is part of the iCore project.
