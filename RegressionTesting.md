# Regression Testing

## Introduction

The Aqsis SVN repository contains a regression test suite that can be used to do test renderings which can be compared to reference images or to compare the output of different renderers.

Each test consists of at least a RIB file or a program that outputs a RIB file. Additionally a test may contain any number of shaders, texturemaps, archive files, etc. The output of a test is one or more image files.

The tests are run by a Python program which launches the appropriate shader compiler and renderer and produces reports as HTML pages.

The entire test suite is located in the SVN repository under the `aqsis/testing/regression` tree which contains the following subdirectories…

* **maps** - Image maps used for the test cases.
* **reference** - Reference images.
* **RIBs** - The actual test cases split up into several categories (each category is a subdirectory).
* **shaders** - Extra shaders used for the test cases.

and the following files…

* **clean.py** - Removes all temporary files (maps, compiled shaders, …)
* **rendertester.py** - This is the command line tool that generates the reports.
* **createrefs.cfg** - Config file to create a new set of reference images.
* **jobs.cfg** - Config file containing jobs.
* **renderers.cfg** - Config file containing renderer definitions.
* **tasks.cfg** - Config file containing tasks.
* **server.py** - Local web server that has to be run when the “interactive” elements on the html pages are supposed to work (i.e. copying reference images).

## Test tool: `rendertester.py`

This command line tool is used to render test cases and process the output in some way. The test cases are called jobs and consist of either a RIB file or a program that generates a RIB file. The test tool doesn't try to figure out the jobs itself but reads them from a config file which has an entry for each job describing the job. These descriptions contain everything necessary to produce an output image given a RenderMan renderer. The test tool can work with any renderer that provides a Shading Language compiler and a command line renderer. The renderers have to be specified in a config file. Finally you have to specify what the test tool is actually supposed to do with the rendering outputs. It therefore offers several tasks it can accomplish. Currently these are…

* creating an overview of all available jobs
* creating a regression test for a particular renderer (i.e. compare each output image with a reference image)
* creating a renderer comparison
* creating a speed comparison

Again you have to specify the tasks you want to be accomplished in a config file.

If you call the test tool without any arguments it reads the following three config files (in the order given)…

* `renderers.cfg`
* `jobs.cfg`
* `tasks.cfg`

Then it creates the output directory (by default `html`) or empties it if it already existed. Then each task in `tasks.cfg` is executed which generates an output page. By default, a task processes all jobs specified in jobs.cfg.

You can call `rendertester.py -h` to get a list of options you can use. Also see the top of the config files for more explanations about each file.

## Requirements

To run the test tool you need…

* [Python](http://www.python.org/) 2.3 or later
* [Python Imaging Library](http://www.pythonware.com/products/pil) (v1.1.5 or later is recommended)
* [Perceptualdiff](http://pdiff.sourceforge.net/) (It's best to use the version of pdiff which is included with the aqsis source. Building pdiff as part of the normal aqsis build is enabled by the `AQSIS_USE_PDIFF` cmake option.)

Some test cases are written in Python and require one more module…

* [CGKit](http://cgkit.sf.net/)

In earlier versions of the test suite, it has been the case that PIL (<1.1.5) had problems reading RGBA TIFF files created by Aqsis. In order to process them anyway the test tool provides an option to filter the image via an external tool so that the result is actually an image that even old versions of PIL can read. In such a case, you need some external tool to process the images such as the netpbm tools…

* [Netpbm](http://netpbm.sf.net/)

The command used for filtering the images can be set via `tiff_conv_cmd()` (see below). By default, no filtering is used as this shouldn't be necessary anymore with a recent version of PIL.

## Usage

Generating the test reports can be as simple as calling the tool without any arguments (while being in the testing/regression directory)…

``` bash
rendertester.py
```

The program will then read the config files `renderers.cfg`, `jobs.cfg` and `tasks.cfg` (in this order) and starts rendering the jobs and creating the output HTML pages in the subdirectory `html`.

You can use options to read in alternative config files, to select or exclude jobs to render and to select a different output directory.

Besides using options you can specify `targets` (similar to makefiles) to select only a subset of tasks to accomplish. Any argument following the options are considered targets and specify either one single task or a list of tasks. By default (using the provided config files) the test tool executes all defined tasks and renders all available jobs. The default tasks will create a job overview page, a regression test for Aqsis, BMRT, Pixie and 3Delight and a renderer comparison. If you only want to render a regression test for Aqsis you can use the target `rt_aqsis`…

``` bash
rendertester.py rt_aqsis
```

If you only want to test a particular feature (say for example, depth of field) using Aqsis you can use the -i option to selecet a test case…

``` bash
rendertester.py -i dof.rib rt_aqsis
```

Then only the file `dof.rib` (which must be defined somewhere in a config file) will be rendered.

## Tasks

There are several reports you can generate using the rendertester script, each one called a task. Currently the tool can accomplish the following tasks…

* **Job Overview** - Renders each job and creates an overview page listing the RIB name, a thumbnail and a description of the job.
* **Regression Test** - Renders each job and compares the output images with reference images.
* **Compare Renderers** - Renders the jobs using several renderers and creates a page showing the resulting images and the render times.
* **Speed Comparison** - Renders the jobs using several renderers and creates a page showing a comparison of the render times.
* **RiCalls** - Creates a list of Ri calls and the jobs that test each call.

You can do any number of tasks with one run of the test tool. Render results are cached between tasks. So for example, if you run a renderer comparison you can get a regression test and job overview for free since the jobs have already been rendered.

For more information about how to set up each task see the config file section.

## Options

You can call `rendertester.py -h` to get a list of options you can use.

```
Usage: rendertester.py [options] [tasks]

The config files are executed as Python code in the following order:
1) renderers 2) jobs 3) tasks. They all use the same namespace so
you can use variables from a previously read config file.

You can specify an empty string as config file name to disable reading
a particular file.

WARNING: At the start of the program the output directory is cleared!

Options:
  -h, --help            show this help message and exit
  -j FILENAME, --jobs=FILENAME
                        Jobs config file (default: jobs.cfg)
  -r FILENAME, --renderers=FILENAME
                        Renderer config file (default: renderers.cfg)
  -t FILENAME, --tasks=FILENAME
                        Renderer config file (default: tasks.cfg)
  -i TESTS, --include=TESTS
                        Only process the specified tests (wildcards allowed)
  -e TESTS, --exclude=TESTS
                        Exclude the specified tests (wildcards allowed)
  -o HTMLDIR, --output=HTMLDIR
                        The output directory (default: html)
  -p NUM, --processes=NUM
                        The number of concurrent render processes
```

* **Option -e / –exclude** - Exclude one or more test cases from being processed. The result is the same as if the jobs were not present in the config files. You can provide a comma separated list of names or use the option several times. A name can also contain wildcards and address several test cases at once.
* **Option -h / –help** - This option displays the above help text.
* **Option -i / –include** - Only include the specified test cases. The result is the same as if only the specified jobs were present in the config files. You can provide a comma separated list of names or use the option several times. A name can also contain wildcards and address several test cases at once.
* **Option -j / –jobs** - Use a different config file instead of `jobs.cfg`. If you pass a directory name then this entire tree is scanned for config files with the name `jobs.cfg`. You can also pass an empty string (””) to disable reading a job config file.
* **Option -o / –output** - Specify the name of the output directory where the generated HTML pages will be stored.
* **Option -r / –renderers** - Use a different config file instead of `renderers.cfg`. If you pass a directory name then this entire tree is scanned for config files with the name `renderers.cfg`. You can also pass an empty string (””) to disable reading a renderer config file.
* **Option -t / –tasks** - Use a different config file instead of `tasks.cfg`. If you pass a directory name then this entire tree is scanned for config files with the name `tasks.cfg`. You can also pass an empty string (””) to disable reading a task config file.
* **Option -p / –processes** - Set the number of rendering processes. The tool will always try to run this many tests concurrently. You can also set this value via the `set_num_processes()` function in a config file. The default value is 1.

The config files are executed as Python code in the following order: 1) renderers 2) jobs 3) tasks. They all use the same namespace so you can use variables from a previously read config file.

You can specify an empty string as config file name to disable reading a particular file. The default config files already include custom config files you can use to add some stuff that only applies to your system, the custom config files are: `custom_renderers.cfg` and `custom_tasks.cfg` (after a fresh checkout, those files don't exist yet, so you have to create them yourself).

WARNING: At the start of the program the output directory is cleared!

## Config Files

The test tool reads in three config files, one for the renderer definitions, one for the render jobs and one for the task definitions. However, this categorization is just a convention, there's really no difference in how those files are processed and if you find it suitable you can stick all information in one single config file.

The config files are executed as Python code, so you can use any valid Python construct inside these files. They all use the same namespace which means you can create variables and use them among config files (which is done for the renderers. For example, the variable aqsis is created in `renderers.cfg` and holds the definition of Aqsis. Later on, in `tasks.cfg` this variable is used to specify the renderer to use).

## Specifying a Renderer Definition

Before you can use a renderer you have to tell the test tool the name of the command line renderer and the shading compiler. You do this as follows:

```
renderer_id = Renderer(shortname,
                       renderer,
                       shadercompiler,
                       rversionopt = None,
                       scversionopt = None,
                       environ = [],
                       slc = None)
```

* shortname - Identifying name (will be used as part of filenames). Each renderer must have a unique shortname!
* renderer - Renderer command.
* shadercompiler - Shading language compiler.
* rversionopt - Option string that has to be specified to get the version (optional).
* scversionopt - Same as above but for the SL compiler (optional).
* environ - A sequence of tuples (environment variable, value) or a dictionary.
* slc - The suffix of a compiled shader (e.g. `”.slx”`). This is an optional value that is only used for determining whether a shader has to be recompiled or not. If the value is not given shaders are always recompiled.

The `renderer_id` is actually just an ordinary Python variable holding the renderer information. You'll use this id in the task definitions.

## Specifying a Job

A render job has the following form:

```
[job_id = ] RenderJob(workingdir,
                      rib,
                      shaders = [],
                      outimagename = None,
                      ricalls = [AUTO],
                      description = "",
                      known_issues = None,
                      cleanup = None,
                      lockfiles = None)
```

* **workingdir** - Before rendering, the current directory is set to this path.
* **rib** - The name of the RIB file to render (relative to workingdir). If the name doesn't end in `”.rib”` then the name is assumed to be a program that outputs a RIB stream to stdout.
* **shaders** - A list of shaders (relative to workingdir) that have to be compiled before rendering (optional).
* **outimagename** - The name of the final output image generated by the RIB or a list of names if the RIB outputs more than one file which should also be tested against reference images. If no name is given, then the name of the RIB/script is used and the suffix is replaced by `'.tif'`.

_**Note:** The output image names have to be unique among 'all' jobs._

* **ricalls** - A list of strings explicitly specifying the Ri calls that are tested by this job. If the list contains the keyword `AUTO` the Ri calls list is created by scanning the RIB stream. Additional calls may still be given. Any call that's explicitly listed will cause the test to appear in bold face under the corresponding call. If this parameter is not set it defaults to `[AUTO]`.
* **description** - A string that describes the purpose of the RIB file. This description is copied verbatim to the output HTML pages, so you may add HTML markup.
* **known_issues** - A string that describes known issues with the test. This means the reference image still is not perfectly all right, but the problem is not relevant to the actual test. This string is copied verbatim to the output HTML pages, so you may add HTML markup.
* **cleanup** - This can be a single string or a list of strings which refer to files that should be removed prior to rendering (the files that are generated by the test). The output images are implicitly part of this list. Be careful to only include files that are generated automatically. As a safety measure, files that refer to locations outside the working directory will trigger an error.
* **lockfiles** - This is a list of strings that refer to files that must be acquired before rendering the image. This can be used to ensure that two tests are not run concurrently if they are writing the same files (for example, when they are using the same texture maps or generating shadow maps that have the same name). The file names don't have to refer to actual files that are used by the test (the files are never accessed on disk), they can just be “group names” (they do get the working directory prepended though which is why they are still called file names). However, it's good practice to actually use the file name that causes the conflict. As soon as two tests contain the same file name (relative to the working directory), those two tests will never be run concurrently. Usually, this parameter is only required for tests that are located in the same directory. Otherwise the working directory is different and temporary files won't cause a conflict.

## Specifying a Task

You can currently specify the following tasks:

```
JobOverview(renderer,
            jobs = AllJobs)
```

Renders each job and creates an overview page listing the RIB name and a thumbnail.

* **renderer** - The renderer instance which should be used to create the thumbnails.
* **jobs** - A list of jobs or AllJobs.

```
RegressionTest(renderer,
               reference,
               jobs = AllJobs,
               cmp_threshold = 0,
               create_references = False)
```

Renders each job and compares the output image with a reference image.

* **renderer** - The renderer instance which should be used to create the tests.
* **reference** - The directory that contains the reference images.
* **jobs** - A list of jobs or `AllJobs`.
* **cmp_threshold** - The threshold used for comparisons (`0=pics` must match exactly)
* **create_references** - If True the task will render the jobs and copy the results into the reference directory. No regression test is done.

```
CompareRenderers(renderers,
                 jobs = AllJobs)
```

Renders the jobs using several renderers and creates a page showing the resulting images and the render times.

* **renderers** - A list of renderer instances.
* **jobs** - A list of jobs or `AllJobs`.

```
SpeedComparison(renderers,
                jobs = AllJobs)
```

Renders the jobs using several renderers and creates a page showing the render times.

* **renderers** - A list of renderer instances.
* **jobs** - A list of jobs or `AllJobs`.

```
RiCalls()
```

Creates a list of Ri calls and the jobs that test each call.

* **jobs** - A list of jobs or AllJobs.

This file is executed as Python code so you can actually use any valid Python construct. “JobOverview”, “RegressionTest”, “CompareRenderers” and “SpeedComparison” are the names of classes, so you can also assign the result to a variable for later use (e.g. as a target or to define a list of tasks).

The jobs can be specified either by providing the job instance or the name of the rib, so you could either write…

```
jobs = [job1, job2, job3]
```

where in your jobs config file you have definitions like…

```
job1 = RenderJob("test_suite", "sphere.rib")
```

or you could write…

```
jobs = ["sphere.rib", "cone.rib", "torus.rib"]
```

If you assign the tasks to variables you can use those as targets when calling `rendertester.py`. You can also group several tasks in a list and use the list name as target. If the rendertester is called without any target then all available tasks are executed.

## Config File Functions

There are some functions you can use in config files to alter the behaviour of the test tool.

* **include_cfg(cfg, recursive=False)** - Read one or more other config files. The argument `'cfg'` points to a config file which is read. If `'recursive'` is False a warning is printed if the file doesn't exist. If `'recursive'` is True no warning is printed and the function tries to read config files with the same name as `'cfg'` in every subdirectory.
* tiff_conv_cmd(cmd) - This function can be used to set a shell command that should be used to filter the output images before further processing them (this was used to convert the image into a format that PIL can actually read. With recent versions of PIL this functionality is not required anymore). The argument cmd is a string that contains the shell command. The substring INPUT and OUTPUT will be replaced by the corresponding file names. In earlier versions of the test tool, the default command has been `tifftopnm INPUT|pnmtotiff -color -truecolor >OUTPUT`, meanwhile the default is to apply no filter operation.
* **pdiff_cmd(cmd)** - This function sets the executable name of the perceptualdiff utility that should be used for comparing images. The default name is `“pdiff”` which was the initial name of the tool, newer versions are called `“perceptualdiff”`. The parameter `cmd` may also contain options. If you set the command to None or an empty string, the usage of pdiff is disabled and a built-in image comparison is used (which is not recommended if you compare against the official set of reference images).
* **set_num_processes(num)** - Set the number of rendering processes, i.e. the tool will always try to run `num` tests concurrently. The value can also be set on the command line via the `-p/–processes` option (which overrides the value set by this function). The default value is 1.

## How to Add a New Test Case

To add a new test case you have to do the following steps:

1. Create the test case. This means you have to create either a RIB or a script that generates a RIB and place the accompanying files (shaders, textures,…) in appropriate places. Please adhere to the guidelines detailed below when creating a test case. If you want to commit the test case into the GIT tree then:
  * The RIB/script should be categorised into an appropriate subdirectory of `testing/regression/RIBs` according to the feature being tested.
    * Use a unique name for the RIB or the script out of all the tests in the suite.
    * Feature tests should be named with a short descriptive name (no spaces in filenames!).
    * Tests for closed bugs from the sourceforge bugtracker should be named following the convention `<description>_bug<number>.rib`, for example `sphere_uv_bug1066350.rib`.
  * If there's a good chance that your shaders or maps will be used by other test cases as well then it is recommended to put them into regression/shaders resp. regression/maps. If those files are quite specific to the test case in question then you can also put the stuff in the directory tree where the RIB itself is located.
2. Once the test case is ready to be rendered you have to create a job description for it. It's recommended to put this config file in the same directory where the RIB is located and call it `jobs.cfg`. The config file at least contains the (unique) name of the RIB or script, the shaders which have to be compiled and a textual description of the test case. Please make the description detailed enough so that it's clear what the test case is actually intended for. By reading the description and viewing the rendered image it should be clear if the test succeeded or failed, even if there is no reference image.
3. If Aqsis renders the test case successfully and the test was positive then you can copy the result image into the reference directory so that bugs introduced in future versions of Aqsis can be detected. If the current version of Aqsis does not succeed in fulfilling the test then please don't commit a reference image.
4. Now you're done. Next time you do a regression test your test case will be included.

### Guidelines for Regression Tests

The following guidelines should be observed when writing a new feature test or creating a test case for a bug:

* Make tests as **fast** as reasonably possible while still displaying the feature or bug. It's very important that the test suite runs quickly to encourage developers to run it often.
* Tests should be **simple** in the sense that they test one feature, and only one feature. Test cases for bugs should be cut down to make them as simple as possible while still displaying the bug.
* Test cases should be **small** in resolution and input-size where possible. Having large images makes the comparison tool (`pdiff`) run slowly, while having large input files wastes network bandwidth and disk space.
  * Keep the output resolution small, less than roughly `400×400` for example.
  * Ensure that the output image is `lzw` compressed (use the `“compression” “lzw”` option to `RiDisplay`).
* Try to **avoid noise** due to psuedo-random sampling.
  * Turn off jittering for tests which don't test the sampling, especially when using a low number of samples per pixel (use `Hider “hidden” “jitter” 0`).
  * For tests which require jittered sampling, make `PixelSamples` high enough to avoid a lot of noise.
* Make sure the test integrates correctly with the test tool:
  * The RIB needs to actually output an image file rather than rendering to the framebuffer.
  * Ensure that the output name of the resulting image is _exactly_ the same as the RIB name, including case sensitivity.

## How to Quickly Render Only Those Test Cases that are Relevant for a Particular RenderMan Feature

* If you only want to run one or two test cases you can specify them on the command line using the `-i` option:

``` bash
rendertester.py -i mytest1.rib, mytest2.rib
```

* If you want to render a group of test cases with similar names you can use the `{-i}` option with wildcards

``` bash
rendertester.py -i bug*.rib
```

(depending on your system you may have to quote `bug*.rib` in order to prevent the shell from expanding it)

* If you want to render all tests in a specific directory tree you can use the -j option and provide the directory name instead of the config file name (but then the config files 'must' be called jobs.cfg)

``` bash
rendertester.py -j RIBs/Primitives
```

* You can create a specific task that only renders a subset of jobs instead of all jobs:

`my_test = RegressionTest( renderer = aqsis, jobs = [“mytest1.rib”, “mytest2.rib”], reference = ref_dir, cmp_threshold = 2)`

Then, to accomplish only this task you can call the test tool as follows

``` bash
rendertester.py my_test
```

## How to Create the Reference Images

If you want to create an entirely new set of reference images you can use the `RegressionTest()` task and set the parameter `“create_references”` to `True`. Then, instead of doing a regression test, the task will render the jobs and copy the resulting images into the reference directory. Please don't overwrite the reference images in the GIT repository (unless you know what you're doing). You can use the config file `createrefs.cfg` to create a private set of reference images which will be stored in the directory “private_reference”. After that you have to adjust the tasks config file and set the variable `“ref_dir”` (at the top of the file) to `“private_reference”`.

If you created a new test case and you only want to add the reference image for that single test then it's probably easier to do that manually.

Individual reference images can be copied to the reference directory via a button on the generated html page. If a test produces a failure, the result page of that test will include a button “Accept Output as Reference” which you can click to use the rendered image as a reference image. In order for this to work you need to run the script `“server.py”` which runs a temporary web server on `“localhost”` that processes the request.
