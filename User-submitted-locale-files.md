```yaml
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

```yaml
# config/locales/passwordless/fr.yml
---
fr:
  passwordless:
    sessions:
      new:
        email:
          label: "Adresse e-mail"
          placeholder: "user@example.com"
        submit: "Connexion"
      create:
        email_sent: "Nous vous avons envoyé un e-mail avec un jeton secret"
        not_found: "Nous n'avons pas pu trouver d'utilisateur avec cette adresse e-mail"
        error: "Une erreur s'est produite"
      show:
        token: "Jeton"
        confirm: "Confirmer"
      errors:
        invalid_token: "Le jeton n'est pas valide"
        session_expired: "Votre session a expiré, veuillez vous reconnecter."
        token_claimed: "Ce lien a déjà été utilisé, essayez d'en demander un nouveau"
      destroy:
        signed_out: "Déconnexion réussie"
    mailer:
      sign_in:
        subject: "Connexion ✨"
        body: |-
          Utiliser ce jeton pour vous connecter: %{token}

          Vous pouvez également vous connecter directement avec ce lien:
          %{magic_link}

```