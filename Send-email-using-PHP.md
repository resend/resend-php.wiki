# Send email using PHP

Learn how to send your first email using the Resend PHP SDK.

> This guide utilizes an open source library contributed by a community member. It’s not developed, maintained, or supported by Resend directly.

## Prerequisites

To get the most out of this guide, you’ll need to:

> [Create an API key.](https://resend.com/api-keys)

## Install

Get the Resend PHP SDK:

[composer]

```bash
composer require resend/client
```

## Send email using plain text

The easiest way to send an email is by using the `text` parameter, which accepts a plain text string.

[index.php]

```php
$resend = Resend::client('re_123456789');

$resend->sendEmail([
    'from' => 'onboarding@resend.dev',
    'to' => 'user@gmail.com',
    'subject' => 'hello world',
    'text' => 'it works!',
]);
```

## Send email using HTML

Alternatively, you can send emails using the `html` parameter.

[index.php]

```php
$resend = Resend::client('re_123456789');

$resend->sendEmail([
    'from' => 'onboarding@resend.dev',
    'to' => 'user@gmail.com',
    'subject' => 'hello world',
    'html' => '<strong>it works!</strong>',
]);
```

## Try it yourself

> [PHP Examples](https://github.com/jayanratna/resend-php/tree/main/examples)
> See the full source code.