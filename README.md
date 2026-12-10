# go-system-toolkit

A small Go library for code that touches the machine. Your code reads the filesystem, current user and stdout through package variables; your tests swap them, and one `Reset` call restores them along with the environment and working directory.

Maturity: Experimental ([what that means](https://runetes.dev/#maturity)).

## Install

You need Go 1.22 or later. There are no external binaries.

```sh
go get github.com/runetes/go-system-toolkit@latest
```

There is no tagged release, so this records a pseudo-version of `main`. The package name is `system`.

## Use it

```go
package demo_test

import (
	"bytes"
	"fmt"
	"os"
	"testing"

	system "github.com/runetes/go-system-toolkit"
	"github.com/spf13/afero"
	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"
)

// Code under test: it touches the system only through the package.
func writeRegion() error {
	region := system.GetenvOrDefault("REGION", "eu-west-1")
	err := afero.WriteFile(system.DefaultFileSystem, "/etc/app/region", []byte(region), 0o644)
	if err != nil {
		return err
	}
	_, err = fmt.Fprintln(system.Stdout, "region", region)
	return err
}

func TestWriteRegion(t *testing.T) {
	t.Cleanup(system.Reset)

	out := &bytes.Buffer{}
	system.Stdout = out
	system.DefaultFileSystem = afero.NewMemMapFs()
	os.Setenv("REGION", "eu-south-2")

	require.NoError(t, writeRegion())

	got, err := afero.ReadFile(system.DefaultFileSystem, "/etc/app/region")
	require.NoError(t, err)
	assert.Equal(t, "eu-south-2", string(got))
	assert.Equal(t, "region eu-south-2\n", out.String())
}
```

## Main functions

| Name | What it does |
| --- | --- |
| `DefaultFileSystem` | The `afero.Fs` your code should use. Starts as the OS filesystem. |
| `CurrentUser` | A `func() (*user.User, error)`. Starts as `user.Current`. |
| `Stdout` | The `io.Writer` to print to. Starts as `os.Stdout`. |
| `Env` | The current environment as a `map[string]string`. |
| `GetenvOrDefault` | The variable, or the fallback when unset (an empty value counts as set). |
| `Reset` | Restore everything listed below. |

`Reset` restores, as they were when the package was first imported: environment variables, working directory, `os.Args`, `http.DefaultClient`, `http.DefaultTransport` and `DefaultFileSystem`. It sets `CurrentUser` back to `user.Current` and `Stdout` to the current `os.Stdout`.

## Known limitations

- All of this is process-wide state. Do not use `t.Parallel()` in tests that replace a variable, change the environment or call `Reset`.
- `Reset` restores the `http.DefaultClient` and `http.DefaultTransport` pointers, not their fields: a changed `Timeout` survives.
- Overwriting an element of `os.Args` in place is not undone; assigning a new slice is.
- Variables set after import, including in `TestMain`, are removed by `Reset`.
- Only code that goes through the package is redirected. `os.ReadFile` still reads the real disk.

## Documentation

- <https://go-system-toolkit.runetes.dev/> (source: [`site/index.html`](site/index.html))
- <https://pkg.go.dev/github.com/runetes/go-system-toolkit>

## Develop

```sh
go test ./...
```

Report bugs in the [issue tracker](https://github.com/runetes/go-system-toolkit/issues).

## Licence

MIT, see [LICENSE](LICENSE). A community fork of [adevinta/go-system-toolkit](https://github.com/adevinta/go-system-toolkit), maintained by Runetes.
