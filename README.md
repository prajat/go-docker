# Go Hot Reload with Docker and Air

A simple Go project setup with Docker hot reloading using [Air](https://github.com/air-verse/air).

## Features

- Go app running inside Docker
- Hot reload on file changes
- Fast local development workflow
- Uses `air` for live reloading

## Requirements

- Docker
- Docker Compose
- Go 1.27+ (optional, for local runs)

## Project Setup

The project uses a Dockerfile like this:

```dockerfile
FROM golang:1.27-alpine

WORKDIR /app

RUN go install github.com/air-verse/air@latest

COPY go.* ./
RUN go mod download

COPY . .

EXPOSE 8080

CMD [ "air", "-c", ".air.toml" ]
```

## How It Works

- The container installs `air`
- Go dependencies are downloaded during build
- Source code is mounted into the container
- `air` watches for changes and rebuilds the app automatically

## Example `.air.toml`

```toml
root = "."
tmp_dir = "tmp"

[build]
  cmd = "go build -o ./tmp/main ."
  bin = "tmp/main"
  full_bin = "./tmp/main"
  include_ext = ["go", "tpl", "tmpl", "html"]
  exclude_dir = ["tmp", "vendor"]
  exclude_file = []
  follow_symlink = true

[log]
  time = true

[misc]
  clean_on_exit = true
```

## Running the Project

### With Docker

```bash
docker build -t go-hot-reload .
docker run --rm -p 8080:8080 -v $(pwd):/app go-hot-reload
```

### With Docker Compose

```bash
docker compose up --build
```

## Development Flow

- Edit Go files
- `air` detects changes
- The app rebuilds automatically
- Refresh the browser or API client to see updates

## Notes

- Make sure `.air.toml` is present in the project root
- If dependencies change, rebuild the Docker image
- Port `8080` can be changed to match your app
