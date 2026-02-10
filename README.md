# Go learning project using Nix-flakes

This repository is a simple Go project to experiment with fundamental features in Go,
managed using Nix flakes for reproducible development environments.

## Prerequisites

- Install [Nix](https://nixos.org/download.html) with flakes support.

## Usage

1. Create a new Go project:
   In the top-level directory, run the following command to create a new Go project inside the `projects` directory:
   ```bash
   mkdir -p projects/hello
   cd projects/hello
   go mod init example.com/go-flake/hello
   ```
   In this part, `example.com` is fake domain name,
   which stands in for "Pretend this module lives under some domain I control."
2. Add `main.go` file:
   ```go
   package main

   import "fmt"

   func main() {
     fmt.Println("hello, go-learning")
   }
   ```

   Run it:
   ```bash
   go run .
   ```
3. Now set up the workspace file at the repo root:
   ```sh
   cd ../../
   go work init./projects/hello
   ```
   When your add new projects later:
   ```sh
   go work use ./projects/basics
   ```

