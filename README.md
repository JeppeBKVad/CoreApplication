# CoreApplication

CoreApplication is a proof-of-concept C# repository used to validate the support agent flow and model a small database-backed application domain.

## What this project contains

The project currently focuses on C# model classes that map application entities to database tables by using table and column attributes.

Key model areas include:

- **Users**: `UserModel` maps to the `users` table and includes lookup helpers for usernames and email addresses.
- **API users / tokens**: `ApiUserModel` maps to the `api_users` table and includes helpers for finding API users by token or owner.
- **Customers**: `CustomerModel` maps to the `customers` table and stores external customer identifiers and timestamps.
- **Customer groups**: `CustomerGroupModel` maps to the `customer_group` table and tracks ownership, status, and timestamps.
- **Customer sales**: `CustomerSaleModel` maps customer records to sale records through the `customer_sale` table.

## Repository layout

```text
CoreApplication/
  Models/        C# domain models and database table mappings
```

## Development

This is a C# project. Use the standard .NET CLI from the repository root when working locally:

```bash
dotnet restore
dotnet build
```

## Notes

This repository is intended as a proof of concept. Some implementation details may be incomplete while the support-agent workflow and application model structure are being validated.
