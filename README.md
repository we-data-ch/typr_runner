# typr_runner

![](img/rtypr.png)

## Info

RStudio addins for [TypR](https://github.com/we-data-ch/typr).

This package does not contain the TypR compiler: it uses the one installed on your system.

## Tutorial

There is a short presentation [video](https://youtu.be/GMo20g__nOc) about this package.

## Installation

1. [Install TypR](https://github.com/we-data-ch/typr#install).
2. Install this package from RStudio:

```r
devtools::install_github("we-data-ch/typr_runner")
```

3. Check that TypR is found:

```r
typr.runner::typr_path()
typr.runner::typr_version()
```

The TypR commands are now in your Addins menu.

### TypR is not found

The executable is searched in the R option `typr.path`, then in the `PATH`, then in the usual
installation folders. RStudio does not always see the same `PATH` as your terminal. If TypR is
installed somewhere else, add its location to your `.Rprofile`:

```r
options(typr.path = "/path/to/typr")
```

Upgrading TypR (`typr upgrade`) does not require reinstalling this package.

# Usage

You can create a new project in a specific place with:

```r
typr.runner::new("/path/of/your/project/folder/project_name")
```

You just have to open your project like any normal RStudio project.

To run a single file, open a saved `.ty` file and click on the `Run TypR file` addin.

# Project's actions

These actions apply to the project of the file open in the editor or, failing that, of the working
directory. Save your files first: TypR reads them from the disk.

## Running

You can click on the `Run TypR project` addin or use

```r
typr.runner::run()
```

## Building

You can click on the `Build TypR project` addin or use

```r
typr.runner::build()
```

## Checking

You can click on the `Check TypR project` addin or use

```r
typr.runner::check()
```

## Testing

You can click on the `Test TypR project` addin or use

```r
typr.runner::test()
```
