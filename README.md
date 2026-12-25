# Julai – Online Shop (ASP.NET Core)

A complete online shop that I designed and built on my own: product pages, cart, payment, customer accounts and an admin area.

> The source code is private because it belongs to a real shop, currently closed to visitors ("coming soon"). I am happy to walk through it in an interview.
>
> Website: [maisonjulai.com](https://maisonjulai.com)

## What customers can do

- Browse products with photo galleries
- Add items to a cart that updates without reloading the page
- Pay online with Stripe
- Create an account, confirm their email and reset their password
- Follow their orders and receive a confirmation email
- Use the site in several languages

## What the admin can do

- Add, edit and delete products, and reorder their photos
- Follow orders, change their status and add a tracking number
- Manage users and admin rights
- Edit the legal pages directly on the site
- Put the site in maintenance mode

## Built with

| Part | Technology |
| --- | --- |
| Backend | C#, ASP.NET Core 8 MVC |
| Database | MySQL, Entity Framework Core (migrations) |
| Accounts and roles | ASP.NET Core Identity |
| Payment | Stripe, with webhooks |
| Emails | MailKit |
| Frontend | Razor, JavaScript, CSS |
| Deployment | Docker |

## How it is organised

```mermaid
flowchart LR
    A[Browser] --> B[Controllers]
    B --> C[Services: orders, emails]
    C --> D[(MySQL)]
    B --> E[Stripe]
    E -- webhook --> B
    C --> F[Email server]
```

- **Controllers** receive the requests: shop, cart, orders, users and admin.
- **Services** hold the business rules, for example order creation in one single place.
- **Stripe webhooks** let the server know when a payment is confirmed.
- **Sign-up requests are limited** to reduce abuse.

## Contact

Genis Bytyqi · [LinkedIn](https://www.linkedin.com/in/genis-bytyqi) · bytyqigenispro@gmail.com
