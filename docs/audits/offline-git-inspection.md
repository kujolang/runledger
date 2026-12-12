# Offline Git inspection

The Git subprocess disables lazy object fetching and remote transport protocols. Local inspections keep their existing output contracts. A repository missing objects required for inspection now follows the existing Git failure handling instead of attempting to fetch data.

Verification used the repository's documented offline suite with Kujo 1.10.0. A local Git wrapper asserts the subprocess environment before invoking real Git. No network fixtures or credentials are needed.
