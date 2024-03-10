You can use [gem rqrcode](https://github.com/whomwah/rqrcode) to generate a QR code to login.

Update `app/views/passwordless/mailer/sign_in.html.erb`:

```erb
<% qrcode = RQRCode::QRCode.new(@magic_link) %>

<% svg = qrcode.as_svg(
  offset: 0,
  color: '000',
  shape_rendering: 'crispEdges',
  module_size: 11,
  viewbox: true, # to control width within div. if "false", width is controlled by module_size
  standalone: true) %>

<div style="width: 200px;">
  <%= raw svg %>
</div>
```

result:

<img width="1278" alt="Screenshot 2024-03-10 at 16 30 48" src="https://github.com/mikker/passwordless/assets/13472945/bec1948d-5ec3-44c6-ab41-937f6e373242">

****

It is tricker to display the QR code in plain-text email. So far this is the closest I got by updating `app/views/passwordless/mailer/sign_in.text.erb`:

```erb
<% qrcode = RQRCode::QRCode.new("http://github.com/") %>
<%= qrcode.to_s.gsub('x', "\u2588") %>
```

<img width="718" alt="Screenshot 2024-03-10 at 18 57 41" src="https://github.com/mikker/passwordless/assets/13472945/7c8ffa37-df72-421e-9ce3-18576ab4a0c7">

🚨 My phone did not manage to read this plain-text QR code. Better solutions would be appreciated