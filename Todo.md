## CLI for CalibrateTBABM

**Difficulty: 2**

Right now, `CalibrateTBABM` has the ability to accept a single flag, `-s`, which specifies the size of the binomial distribution used to calculate density for the observational data. However, this flag will quickly become irrelevant since this `size` quantity is going to depend on which calibration target is under consideration. We need to get rid of the `-s` flag, and simultaneously build a more robust command-line-interface for `CalibrateTBABM` . This will eventually enable several things:

- Reporting of summary information for a particular calibration run on `stderr`
- Dictating whether result directories should be entered (via `setwd()`), or accessed by instructing `EasyCalibrate` to use a prefix when generating a library (where a prefix might be, for example `"./351/"`
- Dictating whether likelihoods should be presented in aggregate, as they are now, or represented as the (un-summed), by-target likelihood values.

1. Create a new branch `arg-parsing`
2. Gracefully remove code pertaining to the `-s` flag from `CalibrateTBABM`
3. Spend 20-30 minutes reading about the [OptParse](https://github.com/trevorld/r-optparse) R package. Install it, and read as much documentation as seems useful.
4. Author a simple R script that takes, as input, a stream of integers on `stdin`. You can assume that each integer will have its own line, and that there is never any unexpected input. I.e., the input will always look like output from the BSD program `seq`.
	- `-m / --multiply`: Return the product of all the numbers
	- `-a / --add`: Return the sum of all the numbers
	- `-l / --logprint`: Return the result as a natural logarithm
	- `-h / --help`: Briefly print the usage of the program to `stderr` and exit.
	- **Errors**: any errors in argument processing result in an error message, and termination of the program. One error would be for a user to specify the multiply and add flag at the same time, or neither.
  
	  Verify that your program works as expected, and create a brief Wiki page on the TBABM repository where you paste the code in and describe what it does.
  
5. Add argument processing code to `CalibrateTBABM`. The options that should be supported are as follows:
	- `-t / --targets filename`: Check to see that `filename` is a valid, readable file. Print a message to `stderr`: `"TargetsSheet" not used (Implementation forthcoming)`, and then proceed as normal.

## Small improvements

**Difficulty: 1**

`CalibrateTBABM` and `WeightLikelihoodsTBABM` make use of several packages. Some of those packages are referenced using `library()` calls. Some others are referenced as `purrr::map()`, `tibble::as_tibble()` etc. Find the calls that make use of the latter syntax, and for each package referenced, add a `requireNamespace()` call below the block of `library()` calls. This way, it will be very obvious to the user if a needed package isn't installed on the user's cluster account yet.

## Archiving

**Difficulty: 3**

`100,000 x 30` files is way too many for the cluster filesystem, so the plan so far is to delete those result files as soon as we don't need them anymore. This point, of course, is reached as soon as we've calculated a likelihood for a particular run.

However, it may well be the case that as we work to calibrate the model, we discover that different combinations of targets, or even different calibration algorithms entirely, work better or worse. But, it's pretty burdensome to run another 100,000 trajectories every time you make a little tweak in the methodology! This is highlighted by the fact that only takes perhaps 0.2 seconds to compute a likelihood for a single trajectory.

A way to circumvent this limitation is to create an archive of the `100,000 x 30` files. Then, if we want to recalibrate, we uncompress the archive and feed the files into CalibrateTBABM through a pipe. (Remember, the 30 comes from the fact that there are around 30 .csv files created for every trajectory/run). 

How do you create such an archive? If you were in the results directory, you could try to do this:

```bash
tar -c * > archive.tar
```

Normally, this command would produce an unzipped archive, called a "tarball," which can then be compressed by another command to produce a gunzipped file (you've seen this as `.tar.gz` before, most likely). 

However, parameter expansion (`*`) works poorly when you have 100,000 directories. This is because Bash expands `*` to a list of all the files in the working directory – and you promptly blow through the OS-level limit on the length of any process's `argv` array!

Assume there was some way around this. Even so, the above command is still inappropriate for our use – since we can't ever have this many files exist, we can't simply wait until they've all accumulated and then archive the whole thing at once.

Instead, `tar` thankfully has an `-r` flag which allows addition of a file to an archive – _after an archive has already been created and populated_.  So, we can simply add result directories to an archive as they become available, and then, if we want, delete the original directory.

Example (note that this code will NOT run as expected in `fish`):

```bash
mkdir f{1..5} # f1/, f2/, ...

# 50 1MB files full of junk, named "1"..."50"
parallel 'head -c1000000 < /dev/random > {}' ::: {1..50}

# Move these files into f1/, ..., f5/
parallel 'mv {}* f{}' ::: {1..5}
mv 6 7 8 9 f1 # Stragglers

touch archive.tar # blank archive

tar -tvf archive.tar # list contents, should be empty

tar -f archive.tar f1 # Adds f1 to archive

# Adds each directory sequentially to archive
echo f{2..5} | xargs tar -rf archive.tar

# list contents, should have everything now
tar -tvf archive.tar
```

### The task

First, conduct a preliminary search to determine if someone has already implemented what we need.

Then, if no suitable solution is preexisting, author a Bash script that takes a list of files on `stdin`, one per line, and adds them to a tarball. An error should be thrown, and the task abandoned, if a duplicate file or directory is detected on `stdin`. The list of files from `stdin` should be echoed to `stdout`, unless an error occurs, in which case only the files successfully added to the archive should be printed to `stdout`.

The following flags should be supported:

- `-g` Gunzip everything at the end.
- `-f` (Required) The name of the archive to be produced

Developing familiarity with `tar`, exit status, `xargs`, maybe `parallel`, and Bash argument processing will be crucial for this task.