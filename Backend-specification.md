Octosign can use different signing backends that are dynamically loaded. The backend can be written in any language and with any directory structure and architecture. There are only three requirements:

* File `backend.yml` in the root directory with information about the backend.
* Use of plaintext communication protocol using the standard streams - standard input, standard output, and standard error.
* Mandatory end-to-end tests.

## Backend information file `backend.yml`

Each backend provides a necessary amount of information for the application, like the name, description, or the executable that should be called. Here is an example of `backend.yml`:

```yaml
name: Electronic signature
description: Advanced electronic signature usable on PDF and other documents.
repository: https://github.com/durasj/octosign-dss
version: 1.0-SNAPSHOT
author: Jakub Ďuraš <jakub@duras.me>
license: MIT
exec: ./jdk/bin/java.exe -jar ./sign.jar
build: bash -e ./dist.sh
```

The config file can define the following properties.

| Property    | Description                                                                | Required           |
| ----------- | -------------------------------------------------------------------------- | ------------------ |
| name        |                                                                            | :black_circle:     |
| description |                                                                            |                    |
| repository  | Optional link to the backend repository                                    |                    |
| version     | SemVer compatible version number.                                          |                    |
| author      |                                                                            |                    |
| license     |                                                                            |                    |
| exec        | Command that is executed when calling backend to perform an operation.     | :black_circle:     |
| build       | Command that is executed to build the backend before bundling it.          | :black_circle:     |

## Building

Each backend is built and included in the application so that it can be run in a predictable environment. The command `build` defined in the configuration should build and copy executable to the directory `./dist` which is the _only_ directory that is bundled with the app. Command defined as `exec` in the configuration is relative to this directory.

## Communication protocol

Backend is always called with operation as the first argument followed by additional arguments that differ between operations, e.g. `./backend meta` or `./backend sign file.pdf`. The backend SHOULD be stateless. Following operations MUST be implemented:

* **`meta`** - Called to get info from the backend about its availability, supported file types, and options it supports.
* **`sign`** - Called to sign the file with file path as an argument, e.g. `sign file.pdf`.
* **`verify`** - Called to verify the file signature with file path as an argument, e.g. `verify file.pdf`.

The UI never sends anything over the STDIO unless it's asked to do so from the backend. The backend CAN, during any operation and at any moment:

* Write error/warning to the STDERR that is immediately displayed.
* Prompt for additional information by writing to the STDOUT.
* Get the current value of any option by writing to the STDOUT.

Ending the process with the exit code 0 signals success. Some operations expect the result on the STDOUT before the process exits. If code other than 0 is used, the backend should always send an error message to the STDERR.

### Operation `meta`

**Argument**: none

**Expected result on STDOUT**: The backend MUST provide at least its status - whether it can be used on the current computer - on the first line. Additional information about supported file types or configurable options is OPTIONAL, on new lines.

Status MUST be "OK" if it can be used, any other string is used as an error message why it could not be used. This gives the backend a chance to check if it has all the necessary resources or if it supports the current platform so it's clear it's ready to sign or verify documents.

Supported file types are OPTIONAL and MUST be a comma-separated - `,` - list in the format `SUPPORTS:item,item` with each item being [MIME type](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types). If not specified, it's assumed the backend supports all file types. Supported types SHOULD be provided regardless of the status. They help the UI narrow down which backend should be used.

Options are OPTIONAL and MUST be a comma-separated - `,` - list in the format `OPTIONS:item,item` with item in the format `keyPath"Private RSA key"("~/.ssh/id_rsa")`. Options MUST be provided regardless of the status. Option values that will be filled by the user are currently assumed to be strings. These options are available on the Settings screen of the application.

**Examples of communication**:

The backend is called by executing `./backend meta`.

A. Example of result written by the backend to the STDOUT that says the backend can be used, it supports PDFs and Microsoft Word documents and can be configured using one option retrievable as `keyPath` that is labeled "Private RSA key" on the Settings screen with default (autodetected) value "~/.ssh/id_rsa":

```
--RESULT--
OK
SUPPORTS:application/pdf,application/msword
OPTIONS:keyPath"Private RSA key"("~/.ssh/id_rsa")
--RESULT--
```

The backend exits with status code 0.

B. Example of result written by the backend to the STDOUT that says the backend can't be used, that it supports all file types, and doesn't support any options:

```
--RESULT--
Required application Example could not be found. Please install it by visiting the site https://example.com.
--RESULT--
```

The backend exits with status code 0.

### Operation `sign`

**Argument**: absolute path to the file

**Expected result on STDOUT**: none

**Examples of communication**:

The backend is called by executing `./backend sign /home/user/file.pdf`.

A. Example of a situation where the backend asks for a file path to the output file by writing to the STDOUT:

```
--PROMPT--
path"Output file"("/home/user/file.pdf")
--PROMPT--
```

And received the answer on STDIN:

```
--PROMPT--
path"/home/user/file-signed.pdf"
--PROMPT--
```

After that, the backend exits with code 0 signaling success.

B. Example of a situation where the backend errors out by writing to the STDERR that the file is corrupted:

```
The provided file could not be signed as it is corrupted.
```

The backend exits with status code 1.

### Operation `verify`

**Argument**: absolute path to the file

**Expected result on STDOUT**: The first line MUST contain a string "SIGNED", "UNSIGNED", or "UNKNOWN" followed by an OPTIONAL description or additional info spanning from one to many following lines.

**Examples of communication**:

The backend is called by executing `./backend verify /home/user/file.pdf`.

A. Example of a situation where the backend can't verify whether the file is already signed or not without giving explanation by writing to the STDOUT:

```
UNKNOWN
```

The backend exits with status code 0.

B. Example of a situation where the backend is able to verify the signature and provides detailed info by writing to the STDOUT:

```
SIGNED
Signed by: John Doe
Date and time: 01/01/1970 12:00 PM
Verified by the third party: Acme Inc.
```

The backend exits with status code 0.

## End-to-end tests

Each backend needs to define a basic set of e2e tests for all of the operations. These tests are run after the backend is built and before it is bundled with the application to verify it is working correctly.

TBD