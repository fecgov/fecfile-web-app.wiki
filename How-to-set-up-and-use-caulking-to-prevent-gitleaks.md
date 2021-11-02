## Repository location
Read the docs and view the repository: https://github.com/cloud-gov/caulking

## How to install
1. You need to clone the caulking repo inside the same directory where you have your git repos cloned. For example, if all of your repos are cloned within the home `~/dev/` directory, you need to `cd` into that directory and clone your caulking repo there. 

2. `git clone git@github.com:cloud-gov/caulking.git`

3. `cd ~/[git_repo_dir]/caulking/`

4. Inside of caulking/check_repos.sh, need to change variable USER_DOMAIN to fec.gov

5. `make install`

## How to run audit on all of your repos
You need to be within the checked out `caulking` directory in order to run audit:

`make audit`

At this point all tests should pass successfully as long as you don't have any keys saved, especially inside of the home `~/.aws` directory

## How to test pre-commit hook is working within a repo
1. Go to any checked out repo
2. `git checkout -b test-branch`
3. `echo "aws_access_key_id = 'werewwerewwerewwerew'" > new_file`
4. `git add new_file`
5. `git commit -m "TEST"`

If a leak is found, the output will look like this:

```
INFO[0000] opening .                                    
{
	"line": "aws_access_key_id = 'werewwerewwerewwerew'",
	"lineNumber": 1,
	"offender": "key_id = 'werewwerewwerewwerew'",
	"offenderEntropy": -1,
	"commit": "0000000000000000000000000000000000000000",
	"repo": "fec-cms",
	"repoURL": "",
	"leakURL": "",
	"rule": "Generic Credential",
	"commitMessage": "",
	"author": "",
	"email": "",
	"file": "new_file",
	"date": "1970-01-01T00:00:00Z",
	"tags": "key, API, generic"
}
INFO[0000] scan time: 16 milliseconds 545 microseconds  
WARN[0000] leaks found: 1                               
Error: gitleaks has detected sensitive information in your changes.
For examples use: CHANGEME|changeme|feedabee|EXAMPLE|23.22.13.113|1234567890
If you know what you are doing you can disable this check using:
    git config --local hooks.gitleaks false; 
    git commit ....; 
    git config --local hooks.gitleaks true; 
```

## Remove gitseekrets configuration
Once you have verified that the new gitleaks caulking tool is working for you, you can remove the gitseekrets config.

1. `cd ~/[git_repo_dir]/caulking/` to the directory of the cloned copy of caulking

2. Run `make clean_seekrets`

## Uninstall gitseekrets
Delete `gitseekret` from your local by:

1. `cd /usr/local/bin`
2. Delete `gitseekret`
3. Run `git seekret -v`, if it is uninstalled, it will have this message "git: 'seekret' is not a git command. See 'git --help'."