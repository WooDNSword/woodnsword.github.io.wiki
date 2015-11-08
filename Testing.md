For the WooDNSword Registrar and Registrant, which are both written in [Go](https://golang.org), a common convention for testing should be followed.

# Naming/placement conventions

## File names

- There should be exactly (no more, no less than) one test file for each `.go` file.
- Each test file should exist in the same directory as the file whose contents it is testing.

## Package names

- Each test file should be in the same package as the file whose contents it is testing.
