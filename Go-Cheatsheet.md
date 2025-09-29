# Help & Version Flags

TL;DR - handle version and help out-of-band so that it works with POSIX, BSD, Go, and subcommand flag styles.

```go
   if len(os.Args) > 1 {
      switch os.Args[1] {
      case "-V", "version", "-version", "--version":
         printVersion()
         return
      case "help", "-help", "--help":
         mainFlags.Usage()
         os.Exit(0)
         return
      }
   }
```

`main.go`:
```go
package main

import (
   "flag"
   "fmt"
)

const (
   name         = "CHANGEME"
   licenseYear  = "20XX"
   licenseOwner = "CHANGE ME"
   licenseType  = "MPL-2.0"
)

// set by GoReleaser via ldflags
var (
   version = "0.0.0-dev"
   commit  = "0000000"
   date    = "0001-01-01T00:00:00Z"
)

// printVersion displays the version, commit, and build date.
func printVersion() {
   fmt.Fprintf(os.Stderr, "%s v%s %s (%s)\n", name, version, commit[:7], date)
   fmt.Fprintf(os.Stderr, "Copyright (C) %s %s\n", licenseYear, licenseOwner)
   fmt.Fprintf(os.Stderr, "Licensed under the %s license\n", licenseType)
}

func main() {
   mainFlags := flag.NewFlagSet("", flag.ContinueOnError)

   var showVersion bool
   mainFlags.BoolVar(&showVersion, "version", false, "Print version and exit")

   mainFlags.Usage = func() {
      printVersion()
      fmt.Fprintf(os.Stderr, "\n")
      fmt.Fprintf(os.Stderr, "USAGE\n")
      fmt.Fprintf(os.Stderr, "   CHANGEME [options] <url>\n")
      mainFlags.PrintDefaults()
   }

   if len(os.Args) > 1 {
      switch os.Args[1] {
      case "-V", "version", "-version", "--version":
         printVersion()
         return
      case "help", "-help", "--help":
         mainFlags.Usage()
         os.Exit(0)
         return
      }
   }

   if err := mainFlags.Parse(os.Args[1:]); err != nil {
      fmt.Println(err)

      mainFlags.Usage()
      os.Exit(1)
      return
   }

   // Handle --version flag after parsing
   if showVersion {
      printVersion()
      return
   }

   // ...
}
```

Note: TinyGo handles ldflags and compile-time variable replacement differently, so they must be set at runtime in `init()`.

```go
// set by GoReleaser via ldflags
var (
   version = ""
   commit  = ""
   date    = ""
)

// workaround for `tinygo` ldflag replacement handling not allowing default values
// See <https://github.com/tinygo-org/tinygo/issues/2976>
func init() {
   if len(version) == 0 {
      version = "0.0.0-dev"
   }
   if len(date) == 0 {
      date = "0001-01-01T00:00:00Z"
   }
   if len(commit) == 0 {
      commit = "0000000"
   }
}
```

# http router

```go
   port := 8080
   flag.IntVar(&port, "port", port, "Port to listen on")

   bind := "127.0.0.1"
   flag.StringVar(&bind, "bind", bind, "Address to bind to")

   // ...

   mux := http.NewServeMux()
   m := mw.New(jsonapi.LogPanics, routes.RequireCustomer)
   mux.HandleFunc("GET /api/greet/{greeting}", m.Handle(routes.Greet))

   addr := fmt.Sprintf("%s:%d", bind, port)
   log.Printf("Listening on %s ...\n", addr)
   log.Fatal(http.ListenAndServe(addr, mux))
```