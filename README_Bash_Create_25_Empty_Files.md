# Bash Automation: Create the Next 25 Empty Files

A beginner-friendly Linux Bash scripting project that creates 25 empty
files per run. Each execution detects the highest existing numbered
filename and continues from the next number automatically.

## Project overview

**Objective:** Automate the creation of batches of 25 empty files using
Bash and `touch`.

Example using the filename prefix `linuxuser`:

  Execution    Files created
  ------------ -------------------------------------
  First run    `linuxuser1` through `linuxuser25`
  Second run   `linuxuser26` through `linuxuser50`
  Third run    `linuxuser51` through `linuxuser75`

The script does not hardcode the starting or ending numbers. It
calculates them from the files already present in the current directory.

## Skills demonstrated

-   Bash scripting
-   Variables and arithmetic expansion
-   `for` loops and conditional statements
-   Filename pattern matching
-   File creation with `touch`
-   Linux file permissions with `chmod`
-   Validation with `ls`, `find`, and `wc`

## Requirements

-   A Linux system or Linux virtual machine
-   An existing SSH or terminal session
-   Bash and standard Linux utilities (`touch`, `ls`, `find`, `wc`)
-   No additional software installation is required

## 1. Create a project directory

Open your SSH terminal and run:

``` bash
mkdir -p ~/bash_file_project
cd ~/bash_file_project
pwd
```

All generated files will be created in this dedicated directory. This
keeps the exercise separate from other files.

## 2. Create the script

Create a file named `create_files.sh`:

``` bash
vi create_files.sh
```

Press `i` to enter insert mode, then paste the script below. Change
`NAME="linuxuser"` to your preferred filename prefix if required.

``` bash
#!/bin/bash

# Filename prefix. Change this to your preferred name.
NAME="linuxuser"

# Highest numbered file found so far.
MAX=0

# Examine names that begin with the prefix and have a numeric suffix.
for FILE in "$NAME"[0-9]*; do
    # If the pattern did not match a real file, skip it.
    [ -e "$FILE" ] || continue

    # Remove the prefix to obtain the suffix.
    NUMBER="${FILE#"$NAME"}"

    # Accept only suffixes made entirely of digits.
    if [[ "$NUMBER" =~ ^[0-9]+$ ]]; then
        # Force decimal interpretation, including for numbers with leading zeroes.
        VALUE=$((10#$NUMBER))

        # Keep the largest number found.
        if (( VALUE > MAX )); then
            MAX=$VALUE
        fi
    fi
done

# Calculate the next batch of 25 numbers.
START=$((MAX + 1))
END=$((MAX + 25))

echo "Creating 25 empty files..."

for (( i=START; i<=END; i++ )); do
    touch "${NAME}${i}"
done

echo "Files created successfully!"
echo "Created files from ${NAME}${START} to ${NAME}${END}"
```

Save and exit `vi`:

1.  Press `Esc`.
2.  Type `:wq`.
3.  Press `Enter`.

## 3. Make the script executable

``` bash
chmod +x create_files.sh
```

Check the permissions:

``` bash
ls -l create_files.sh
```

The permission string should contain `x`, for example `-rwxr-xr-x`.

## 4. Run the script for the first time

``` bash
./create_files.sh
```

Expected output in a new, empty project directory:

``` text
Creating 25 empty files...
Files created successfully!
Created files from linuxuser1 to linuxuser25
```

The first run creates `linuxuser1` through `linuxuser25`.

## 5. Verify the first batch

Show a detailed listing:

``` bash
ls -l
```

Show only generated files:

``` bash
ls -l linuxuser*
```

Check the number of generated files:

``` bash
find . -maxdepth 1 -type f -name 'linuxuser[0-9]*' | wc -l
```

Expected count:

``` text
25
```

Check that all generated files are zero bytes:

``` bash
find . -maxdepth 1 -type f -name 'linuxuser[0-9]*' -size 0c | wc -l
```

Expected output:

``` text
25
```

## 6. Run the script a second time

Run the same command again. Do not edit the script or change the
numbers:

``` bash
./create_files.sh
```

Expected output:

``` text
Creating 25 empty files...
Files created successfully!
Created files from linuxuser26 to linuxuser50
```

The script finds `linuxuser25`, calculates the next number as 26, and
creates the next 25 files.

## 7. Validate the second batch and full directory

Display a long listing:

``` bash
ls -lh
```

Display only generated files:

``` bash
ls -l linuxuser*
```

Count the generated files:

``` bash
find . -maxdepth 1 -type f -name 'linuxuser[0-9]*' | wc -l
```

Expected output after two runs:

``` text
50
```

Count zero-byte generated files:

``` bash
find . -maxdepth 1 -type f -name 'linuxuser[0-9]*' -size 0c | wc -l
```

Expected output:

``` text
50
```

To see the last 30 lines of the directory listing:

``` bash
ls -l | tail -30
```

## 8. How the script works

  -----------------------------------------------------------------------
  Code                                Explanation
  ----------------------------------- -----------------------------------
  `#!/bin/bash`                       Runs the script with Bash.

  `NAME="linuxuser"`                  Sets the prefix used in generated
                                      filenames.

  `MAX=0`                             Starts the highest-number tracker
                                      at zero.

  `for FILE in "$NAME"[0-9]*`         Loops over names matching the
                                      prefix followed by a digit.

  `[ -e "$FILE" ] || continue`        Skips the unmatched pattern when no
                                      files exist.

  `${FILE#"$NAME"}`                   Removes the prefix, leaving the
                                      numeric suffix.

  `[[ "$NUMBER" =~ ^[0-9]+$ ]]`       Ensures the suffix contains digits
                                      only.

  `10#$NUMBER`                        Interprets the suffix as a decimal
                                      number.

  `MAX=$VALUE`                        Updates the highest number when a
                                      larger one is found.

  `START=$((MAX + 1))`                Calculates the next starting
                                      number.

  `END=$((MAX + 25))`                 Calculates the final number in this
                                      batch.

  `touch "${NAME}${i}"`               Creates an empty file if it does
                                      not already exist.
  -----------------------------------------------------------------------

## 9. Important notes and limitations

-   Run the script from the project directory containing the generated
    files. It checks the **current directory**, not every directory on
    the server.
-   Keep the filename prefix consistent between runs. If you change
    `NAME`, the script treats that as a different sequence.
-   The script expects the numeric suffix to be a positive integer, such
    as `linuxuser12`.
-   Existing numbered files are not overwritten by `touch`; their
    contents and timestamps may be affected only if `touch` is run on an
    existing file. Under normal use, the script calculates the next
    unused sequence number.
-   If multiple copies of the script run simultaneously in the same
    directory, they could calculate the same next range. Run one copy at
    a time.
-   The script is intended for a clean practice directory. Do not test
    it in a directory containing important files with the same prefix.

## 10. Optional cleanup

Only after you have finished validating the project, you can remove the
generated practice files:

``` bash
rm -f linuxuser[0-9]*
```

This command permanently removes matching files in the current
directory. Check your location with `pwd` and review the matching files
with `ls -l linuxuser*` before running it. Do not run it if you want to
keep the project output.

## 11. Suggested GitHub repository structure

``` text
bash-create-25-files/
├── README.md
└── create_files.sh
```

Keep the executable script as a separate file in the repository so that
other people can clone and run it.

## 12. Upload the project to GitHub

After creating `create_files.sh` and saving this README in the same
project folder:

``` bash
git init
git add README.md create_files.sh
git commit -m "Add Bash script to create numbered batches of 25 empty files"
```

Create an empty repository on GitHub, then connect it using your
repository URL:

``` bash
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/bash-create-25-files.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username and use the URL of the
repository you created. GitHub may ask you to authenticate.

## Expected final result

After running the script twice in the project directory:

-   50 generated files exist.
-   Filenames range from `linuxuser1` to `linuxuser50`.
-   Each generated file is empty (zero bytes).
-   Running the script again creates the next batch, `linuxuser51`
    through `linuxuser75`.

------------------------------------------------------------------------

**Project type:** Linux Administration / Bash Scripting\
**Level:** Beginner\
**Primary language:** Bash
