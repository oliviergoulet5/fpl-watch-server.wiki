# Environment Setup
### .gitignore
```.gitignore
node_modules/
.vscode
dist/
**/*.sql
**/*.env
migrations/
```
### Environment Variables
```env
# Database
DB_USER='<username>'
COOKIE_SECRET='<random string>'
MASTER_PASS='<master password>'

# Amazon Web Services
AWS_ACCESS_KEY_ID='<access key id>'
AWS_SECRET_ACCESS_KEY='<secret key>'
S3_BUCKET='<bucket name>'

# Prisma
DATABASE_URL='postgresql://<database username>:<database password>@localhost:<port>/fplwatch?schema=public'
```

# Database
### User Sessions
To create the user session table, write the following:
```sql
CREATE TABLE "user_session" (
  "sid" varchar NOT NULL COLLATE "default",
	"sess" json NOT NULL,
	"expire" timestamp(6) NOT NULL
)
WITH (OIDS=FALSE);

ALTER TABLE "user_session" ADD CONSTRAINT "session_pkey" PRIMARY KEY ("sid") NOT DEFERRABLE INITIALLY IMMEDIATE;

CREATE INDEX "IDX_session_expire" ON "user_session" ("expire");
```
