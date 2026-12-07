# tool-sftp-server

A local TypeScript SFTP server for testing file transfers. It listens on an SSH/SFTP port and exposes files through the `sftp-server-files/` directory.

## Setup

Requirements:

- Node.js
- npm
- SFTP client, such as `sftp` or an IDE/FTP extension
- A host key stored in `src/host.key` (the repository does not contain this file)

Install dependencies:

```bash
npm install
```

Create the storage directory:

```bash
mkdir sftp-server-files
```

## Run

Start the server with:

```bash
npm start
```

By default, it listens on:

- Host: `127.0.0.1`
- Port: `5556`

These can be changed with environment variables:

```bash
SFTP_HOSTNAME=127.0.0.1 SFTP_PORT=5556 npm start
```

## Connect

The current authentication implementation contains fixed credentials:

- Username: `10x-redoxengine`
- Password: `fill-in`

Connect from an SFTP client:

```bash
sftp -P 5556 10x-redoxengine@127.0.0.1
```

## File behavior

Uploads and downloads are stored in `sftp-server-files/`:

- `/filename.ext` → `./sftp-server-files/filename.ext`
- `/tmp/filename.ext` → `./sftp-server-files/tmp/filename.ext`

The server supports opening, reading, writing, listing directories, renaming, deleting, and statting files. Nested paths are flattened or limited to the configured storage directory.

## Development

Additional package scripts include:

```bash
npm run compile       # Compile TypeScript
npm run lint          # Run ESLint
npm run prettify      # Format source files
npm run prettier:check # Check formatting
npm test              # Run Mocha tests
```

> **Security note:** The server is intended for local testing. Authentication and public-key handling are incomplete, and it currently exposes fixed credentials. Do not expose it directly to the internet.
