```ruby
# config/locales/passwordless/uk.yml
---
uk:
  passwordless:
    sessions:
      create:
        session_expired: 'Ваш сеанс закінчився, будь ласка увійдіть знову.'
        email_sent_if_record_found: "Якщо ми знайшли вас у системі, ми надіслали вам електронного листа."
        token_claimed: "Це посилання вже використовувалося, спробуйте надіслати запит на посилання ще раз"
      new:
        submit: 'Надіслати магічне посилання'
    mailer:
      subject: "Ваше магічне посилання ✨"
      magic_link: "Ось ваше магічне посилання: %{link}"
```
Interesting observation: `ua` - country code, however some usually `uk` is used for `ukrainian` **language** code. Like `en` language for `us` country