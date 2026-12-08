# Apache OpenDAL™ Go Binding Services Release

This repository provides prebuilt service modules for Apache OpenDAL™ Go
releases through `v0.1.16`. Existing applications can keep their current
module versions. The [published tags](https://github.com/apache/opendal-go-services/tags)
remain available, including service tags such as `fs/v0.1.16`.

The [main Go binding](https://github.com/apache/opendal/tree/main/bindings/go)
replaces these service modules starting with `bindings/go/v0.2.0`. The five
platform companion modules for this version are available in the
[OpenDAL `v0.60.0` release](https://github.com/apache/opendal/releases/tag/v0.60.0).

Once `v0.2.0` is available through the Go module proxy, use Go 1.26 or later
and run `go get github.com/apache/opendal/bindings/go@v0.2.0`. Remove the old
service imports and module requirements, and pass the service name to the
constructor, for example `opendal.NewOperator("fs", opts)`. See the
[upgrade guide](https://github.com/apache/opendal/blob/v0.60.0/bindings/go/upgrade.md)
for other API changes and the
[release tracking issue](https://github.com/apache/opendal/issues/9507) for
availability.

## Branding

The first and most prominent mentions must use the full form: **Apache OpenDAL™** of the name for any individual usage (webpage, handout, slides, etc.) Depending on the context and writing style, you should use the full form of the name sufficiently often to ensure that readers clearly understand the association of both the OpenDAL project and the OpenDAL software product to the ASF as the parent organization.

For more details, see the [Apache Product Name Usage Guide](https://www.apache.org/foundation/marks/guide).

## License and Trademarks

Licensed under the Apache License, Version 2.0: http://www.apache.org/licenses/LICENSE-2.0

Apache OpenDAL, OpenDAL, and Apache are either registered trademarks or trademarks of the Apache Software Foundation.
