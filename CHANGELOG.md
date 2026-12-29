Unreleased Changes
------------------

2.0.1 (2026-12-29)
------------------

* Issue - Avoid duplicate `aws-actiondispatch-dynamodb` entries in client User-Agent framework lists.

2.0.0 (2026-12-04)
------------------

* Feature - [Major Version] Bump `aws-sessionstore-dynamodb` version to `~> 4`. The default `:serializer` is now `:json` instead of `:marshal`. To migrate existing sessions, set `:serializer` to `:json_allow_marshal`.

1.0.0 (2024-11-21)
------------------

* Feature - [Major Version] Bump major version to 1.0.0.

* Issue - Drop support for any non-aws prefixed configuration keys.

* Issue - Drop support for the `:dynamodb_store` configuration name.

0.2.0 (2024-11-17)
------------------

* Issue - Bump `aws-sessionstore-dynamodb` version to `~> 3` to fix private method calling.

0.1.0 (2024-11-16)
------------------

* Feature - Initial version of this gem.
