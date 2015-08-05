# General information

When you launch qjobs, it reads from the config file and from command line
arguments which output do you want. Then, it gets and parses the xml output of
qstat. Some minor processings are done (such as computing the elapsed time
since submission/start time, or the number of jobs per state). The output is
then done according to the wanted format.

# Output options

## `-i, --items`

## `-o, --out [ITEMS]`

## `-t, --total [ITEMS]`

## `-u, --users [USR1,USR2,...]`

## `-f, --file FILE`

# Formatting options

`--reverse`, `--sort`, `--elapsed_format`, `--sep`, `--out_format`,
`--width_tot` `--sep_tot`, `--mute`

# Configuration options

`--config`, `--default_config`, `--edit_config`, `--edit_interactive`
