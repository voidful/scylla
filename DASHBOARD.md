# Checking the dashboard with synthetic data

Review the [frontend](frontend) with a local fixture that contains no real addresses or credentials. Try an empty response, one unavailable entry and a stale timestamp. Check that errors can be distinguished from an empty result and that timestamps include enough context to interpret their age.

Keep the test offline. Compare the expected fields with the [tests](tests), [English documentation](docs) and [Chinese documentation](docs_zh) in this checkout.
