Octosign can use different signing backends that are dynamically loaded. The backend can be written in any language and with any directory structure and architecture. There are only three requirements:

* File `backend.yml` in the root directory with information about the backend.
* Use of plaintext communication protocol using the STDIO.
* Mandatory end-to-end tests.

## Backend information file `backend.yml`

Each backend provides a necessary amount of information for the application like the name, description or the executable that should be called. Here is an example of a minimal `backend.yml`:

```yaml
name: Simple backend
```

The backend can define various properties.

| Property  | Description   | Required           | Default           |
| --------- | ------------- | ------------------ | ----------------- |
| name      | Description   | :black_circle:     |                   |

## Communication protocol

## End-to-end tests
