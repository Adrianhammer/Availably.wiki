# Guide: Configure Supabase <img width="50" alt="image" src="https://github.com/user-attachments/assets/fdf3b627-4cc4-4578-a5cc-7afef77adbb5" /> Connection via .NET User Secrets 


Use this guide to securely store your Supabase PostgreSQL connection string on your local machine without checking it into Git.

---

## 1. Navigate to Your Project Folder

Open a terminal and `cd` into the folder containing your `.csproj`. For example:

```bash
cd path/to/Availably/Availably
```

---

## 2. Initialize User Secrets

Run this command once to create a User-Secrets ID in your project:

```bash
dotnet user-secrets init
```

You should see a new `<UserSecretsId>` element added to your `Availably.csproj`.

---

## 3. Store Your Supabase Connection String

Run this command, replacing the `Server`, `Password`, etc. with your real values:

```bash
dotnet user-secrets set "ConnectionStrings:DefaultConnection" \
  "User Id=postgres.ovkppumrxzstlifwwvrq;Password=SUPABASE-PWD;\
Server=aws-0-eu-north-1.pooler.supabase.com;Port=6543;Database=postgres"
```

- **Key**: `ConnectionStrings:DefaultConnection`  
- **Value**: your full Postgres connection string in the format:

  ```
  User Id=<username>;Password=<password>;Server=<host>;Port=<port>;Database=<db>
  ```

---

## 4. Verify Your Secrets

To confirm your secret is stored locally:

```bash
dotnet user-secrets list
```

You should see:
```bash
ConnectionStrings:DefaultConnection = User Id=postgres.ovkppumrxzstlifwwvrq;Password=...;Server=...;Port=6543;Database=postgres
```