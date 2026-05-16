# Examples

## Basic Dry Run

`ash
backupverify --backup ./backup.tar.gz --dry-run
`

## Help And Version

`ash
backupverify --help
backupverify --version
`

## With Config

`ash
cp config/config.example.env config/config.env
backupverify --config config/config.env --dry-run
`

Use disposable test paths while learning the tool. Avoid pointing early test runs at important production data.
