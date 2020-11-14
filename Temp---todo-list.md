make startProcess cope with non-string arguemtns

add a way to tell PySys to enable Python code coverage on itself

descriptor loader API: if we pass in a longPathSafe path then adding . to it will lead to error unless we also do a fromLongPathSafe efore normpath; better to just pass a non-long path safe?
		inputdir = toLongPathSafe(os.path.normpath(fromLongPathSafe(os.path.join(os.path.dirname(parentDirDefaults.file), parentDirDefaults.input))))
	

descriptor loading: might want ability to forcibly override testDir OR else allow file to not be the descriptor (?)
	definitely create a helper method that initiatializes a descriptor with defaults from parentDirConfig if available or else standard defaults

	might want a want to provide an output dir prefix to avoid deep nesting? not sure
		e.g. if output dir ends with a _ then just suffix it?
		
	run fromLongPathSafe on descriptor testDir directories since it really confuses all kind of stuff (e.g. TEMP dir)


junit parser in pysys-core?

check if we can force color output mode even when piping the output. --color cmd line option?

add a perf test with a plugin and a few config options, see how much slower it is
	and caling test complete in record mode a default projectconfig and 10 files in the output directory

add a safe os.listdir (maybe with a filter option based on DirEntry?)




self.runner.waitForSharedSetup(key, callable) # callable is given the key and the runner
	result = self.runner.sharedSetup({'kind':'javaCompile', path:xx%s'%classesdir, callable, retryTestLaterIfUnavailable) # callable is given the key and the runner
		# may be a simple dict (in which case, serializable)

	either does it, or pauses until it has

	add a waitForCondition that logs a message if takes more than 10s to start, and optionally at the end
		and returns the result

explore whetehr we can send a termination signal to processes before killing them - needs a separate console. 

think about whether allocateStdOutError is actually safe when starting background processes. Maybe better to keep track without using the filesystem?

         

could do automatic coersion based on setting a callable wrapping the default value (kindof cool because can implement without breaking anything). (but tricky if it gets overridden by both userdata and runner xargs, but maybe that's not very likely). e.g. foo = ShellArgsValue(''). Or DurationValue(...) Callable accepts converts the argument (or None) to the correct type. foo = lambda value: (value or '').split(',') would be simplest
	but more powerful is making them mutable with a no-args thing to get the value out:
	
		foo = ShellArgsValueHolder('')
		
		setKeywordArgs: updates foo.value
		then finally crystalize the value by invoking the callable - but we have no code that has the list of things to do that for
		
		on reflection, that's no simpler than doing it manually!
		
		best solution: have a decorator that registers a type-coersion method to be called when the final value has been set
		-> also has the advantage that it can do it to things which aren't overridden (also useful for expanding project props)

         
add this to misc:
	shlex.split(self.defaultCompilerArgs.replace(u'\\',u'\\\\'))


add fileutils.safeglob that throws if missing
	and sorts the results
	and also supports: Changed in version 3.5: Support for recursive globs using “**”.
	and also has an option to return exactly one item (e.g. expected=">=1" or "==1")


change default pysystest.xml to specify run.py not run

optimize detectCore - stat's every file!

assertThat - better diffs for lists (added vs removed items)

modes: allow removal of inherited modes using ! ??

waitForGrep - add quiet flag
maybe startprocess  should have an onComplete() liek the onError? could be used for tailing background log contents, checking for errors etc

         
rename getExprFromFile to grep/tryGrep/grepOrNone or grepLine/grepLines, and maybe have returning None as the default. Probably jsut "grep" is simplest? think  about use cases
	have an argument to indicate how many are expected like we do for globbing?

if module and not module.endswith('.py'): module = module+'.py'

         
a placeholder representing the absolute path of the test dir for use in user-data e.g. to set a log4j config file path from the input dir
maybe also an option on user-data (and property?) to convert slashes e.g. to / for linux. in general, could be a regex sub? ideally do it in expandPropertes() so it can be used from anywhere. e.g. {fooBar/} {fooBar:replace:[\]->/} or {fooBar:replace:[/]->/} or ${eval:os.path.normpath(project.x)}
define ${/} as the OS path separator char

simplify default test descriptor template so it load faster?

descriptor run should permit loading classes from PYTHONPATH if module is empty 

add a hint= or message= to display in the error message if a property cannot be resolved e.g. "Don't forget to run the build" etc
           
self.defaultClasspath.append(self.java.compile('...'))

GitHub Actions writer should log  all published categories (output names)

add a test for wrong indentation in the template files

maybe add cache to default workflow?

logFileCOntents shoudl do it in a single log statement, unless coloring support is needed

permit callRecord to be passed to assertThat (perhaps with a __ prefix)

coloring shoudl accept a list of colours, corresponding to the arguments
	also should accept an outcome as an input - just need to do str(outcome).lower() on all input and we're fine

add a long-path-safe os.walk method. actually make recursive scandir is better! and with some ignores

allow = character in mode string

use sys.getwindowsversion(major=6, minor=2, build=9200, platform=2, service_pack='') to add Server info to Windows version in runDetails
	or jsut read it from the registry ourselves - want a nice display string!

make sure we don't follow symlinks when doign test cleanup

add an onError method to waitForGrep



add .pysysignore files to writers especially the test outcome one... or just exclude directories starting with _ that are at the top level?


explore use of python unittest asserts e.g. self.assertEqual(response.status_code, 200) - could instantiate that class from any pysys test? can we jsut make sure we show the errors in a nice way?


with self.logPrefix('..')

"found while Waiting for " - in waitForGrep; fix the capital W

Project ${...} properties can be used in the path.

remove codeCoverage from performance runDetails if disableCoverage=True

add a substitution variable or simlar into makeproject template

add a startProcess() argument that causes stdout/err to be read a strings rather than written to the file (unless process fails)

coverage: add a list of tests that contributed to the coverage

add testCycle= to writer API instead of cycle, and make it 1-based not zero-based

need a line mapper that sorts the file for diff purposes

if process fails and 1st line of stderr contains lowercase error/failed/exception, display it in the error reason

add an easy way to customize file encodings, so an individual test or plugin can add patterns (?) actually, the latter may be less useful. Perhaps just allowing <default-file-encoding> away from teh parent <default-file-encodings> node would be enough for the latter. But nice to have a way in a single test of configuring default encodings for files that are opened repeatedly


print at start of running a foreground process when it takes more than 30seconds (including hte timeout)

report perf result should include mode in resultDetails if no other resultDetails is specified and there is a mode

maybe make this work:
	pysys3 run demo-tests\ProjectProperties

maybe make writer.file/logfile work i.e. set an attribute called file or logfile (at least if there's a static one?)


---
watchdog thread for tests that may be hanging




----


better ctrl+c handling in multi-threaded test runs. maybe special handling for when processUser is executing cleanup(), but result of the time something like:

	@staticmethod
	def sleep(secs):
		"""
		Performs a time.sleep() for the specified time, or raises a KeyboardInterrupt if the main thread has been 
		interrupted and the test run ought to terminate as soon as possible. 
		
		Always use this method instead of time.sleep(). 
		
		:param float secs: The time to sleep for. 
		:raises KeyboardInterrupt: If the test run is requested to terminate due to a keyboard interrupt. 
		"""
		if ProcessUser._handlingKeyboardInterrupt: raise KeyboardInterrupt('Interrupted while waiting')
		time.sleep(secs)
		if ProcessUser._handlingKeyboardInterrupt: raise KeyboardInterrupt('Interrupted while waiting')


----

pysys make templates: need to be able to create empty dirs

need to log the path to testdir if different from cwd, maybe in the header

add a test that accesses lots of modules using the "import pysys" import


HTML output report would be nice
would like a way to parse junit reports

make an arch diagram showing:

baserunner -> descriptors -> modes -> test objs
|
\- writers


<test-maker-template name="foo" contents="./*, ${pysysTemplates}/pysystest.xml">


first one is the default
------


do some module re-org?
	e.g. add pysys.Project as a replacement for XML, and pysys.BaseTest as a replacement for .basetest
	give some serious thought to process wrapper too

	# import some very commonly used classes so they can be accessed directly via pysys.XXX
	from pysys.basetest import BaseTest
	from pysys.baserunner import BaseRunner
	from pysys.xml.descriptor import TestDescriptor
	from pysys.xml.project import Project
	from pysys.process import Process



need a generic method to do type coersing that can be called from anywhere. maybe make the ProcessUser one static?



orderedGrep - to support sequential= flag



add printing of failures logs option to text file logger, and definitely print a full list of the failed tests at the end. and a summary

add doc for default test descriptor and dirconfig



create a plugin API that makes it possible chain DescriptorLoaders. Maybe also to add RunDetails, and BaseTest.ext.XXXX members. 
	nice to have a concept of a test that generates additional tests e.g. for doctests, unittests, etc


add a purge=false and --record=false cmd line option? (like -Xfoo=bar)


should archiver have an option to delete original files? to avoid running out of disk space. it's a bit dicey. maybe rename --purge to --autoClean failures|all|none ? maybe start purging after a certain number of bytes is hit


option to include test directory in the header when executing a test, to help with triage(?)

- add pylint - at least for indentation



prevent calling os.chdir from PySys, if we can do it safely

waitForGrep should have a general-purpose callback to determine whether to terminate early?
	maybe allow non-error termination of the wait?
	maybe have a test self.startTime so people can calculate duration?


----

add a JSON output writer


add a decorator mechanism to allow extra setup and cleanup functions to be added (saves need to overriding setup())


- add a mechanism for running pysys in a child docker container and then aggregating test results from it as if they came from the parent (??)
	basically needs a mechanism to have a special testId registered as a parent i.e. one thing to run, generates multiple children. could also be useful for the junit use case


add proper doc for project and descriptor file formats

add a method for pretty-printing durations?

try putting IS_WINDOWS onto basetest?


rework descriptor type (change to performance, correctness, robustness, unit, etc)

add a processType to Process which defaults to basename (minus .* suffixes and numbers etc), e.g. to distinguish Java vs Python processes etc
	add a userdata dict into process

add a project proeprty that exectes an eval(). Then we can substitute project properties into usage strings easily. :) Make sure the eval happens after all paths have been imported, and that other project props are available (maybe have "project" available in the eval scope? or projectProperties?)


property validator eval (could be used to encode enums self-descriptively). not sure it's useful? add attribute to convert to bool/int/float?


probably create a sample dir descriptor in the default project, to help people get started



add a modevalidator() method, maybe on the basetest? could have it fail the test if not one of the valid modes. but could implement that manually. 

could have <project-run-help os_specific="'foo' if IS_WINDOWS else 'bar'" custom_text="getCustomHelpText()">
The default value is ${os_specific}.

$custom_text
</project-run-help>

using safe_substitute
7
---


add changelog sectino for new project proeprties


with NO parsing:
4700

6000 with no ignores

do API OBJECTS check

join is a surprising hotspot!
   719|       818|    0.0139527|  1.70571e-05|  0.23%|					if pathexists(os.path.join(root, d, ignorefile)):

maybe could avoid this?
   719|       818|    0.0139527|  1.70571e-05|  0.23%|					if pathexists(os.path.join(root, d, ignorefile)):

exremely expenive:
   802|       401|   0.00394416|  9.83581e-06|  0.07%|		d = copy.deepcopy(defaults) # our new descriptor starts with the defaults THIS maybe expensive


pysys wishlist
--------------

nice features:
- speed up parsing test descriptors??

---
	and shorten what we print if it didn't fail
	(fmt, [fstring,resolvedvalue])
	


pluggable "pysys make" - with multiple named templates, and the default one named in the test dir

normalize paths in project properties (avoid ..'s)

pysys performance LIST

- update getExprFromFile to get multiple lines - first matching the expression, later ones NOT, which could be used for errors, and also for comparing bits of readme's etc. 

- finish performance comparison logic by adding comparer. Maybe create a generic CSV read/write utility?


- add waitForCondition

- can we have a standard project property for the test out dir? (case insensitive regex?)

- test to check for wrong indentation and tabs not spaces; maybe rst check too (perhaps if DOC_AND_DEPLOY env var is set, it could give na error if not installed?)

- debug why Ctrl+C doesn't work on Windows for parallel runs. Maybe something about join??

- runInReverse option. default sort order per project

needs design:
- junit and doctest integration
- fix cleanup to not delete empty dirs, since might be important; or maybe have a basetest flag to define the behaviour

maybe:

- screenshot showing test result

Add a way to add env vars to started processes, e.g. PYSYS_ENV_<envvarname> or a cmd line option. e.g. for JAVA_OPTIONS, valgrind, etc
"unicoding environment needs moving into the PySys framework" in startProcess

addValidationFunction() - to avoid:
	An alternative approach if you have logic that is definitely needed in all your tests is to have the basetest 
	call registerCleanupFunction() and perform the validation steps. This allows extra conditions to be added to all 
	tess without the need to modify individual tests. 


- default output dir changes - e.g. pysys-output-win
- writer logfile ought to be customizable with properties
- add constants for i18n testing?
- better error handling in project XML
- add logging of how long it takes to walk and parse project files - and maybe optimize that?
- comparing performance files
    pysysperf.py
	compare baseline.csv <inputfiles> where input files can be aggregated or not
		print differences between baseline and output on stderr
		complain about anything that is missing from baseline or run

	compare baseline.csv <inputfiles> where input files can be aggregated or not
		print differences between baseline and output on stderr
		complain about anything that is missing from baseline or run
	
	compare baseline.csv <inputfiles> where input files can be aggregated or not
	
- resource-based locking. method accepts a test descriptor, obj and runner, returns resourceName,resourceCost; default delegates to basetest. essentially each resource is a semaphore. examples: CPUCores,3, memoryMB,4, browserX,1. pysysWorkerThreads, ...
	need to find a better name, as "resource" is already used elswhere (addResource)
	want costs to be entered in basetest/test class, in descriptor, default in runner
	budget to be determined by runner class and/or project settings
	read resources from property info in proejct?
	special case cost of -1 which means exclusive, no other tests may execute at the same time. use that for performance 
	
	log a message if delaying startup by more than 5 secs
	and abort waiting if test run is suspended
	
	optimizations: if [waiting for more than X seconds or Y tests or] got more than Z waiting tests, pre-reserve the resources for the test at the front of the queue (including the exclusivity) which would stop other tests beginning
	
	first: just a method in the runner that decides if a specific test can run now, and other for when it's done
- ability to specify test maker and/or just basetest class based on that directory


- add processName= to getDefaultFileEncoding ??
- maybe change writer configuration to match others?

- pysys JSON output mode, also for perforance

Next major release
------------------
- set self.output= in runner to include testoutdir like we do in basetest, since cwd isn't a great default


Apama tests
-----------
- make the link to run.py/descriptor work
- docker extensions: fix namespacing of persistent volume - hostpath
 - ctrl+c - disable stdin on unix?
- multiple modes for running with multipel python versions locally - only if categoryId is None
- EPL/Java coverage

Commands
--------
/apama-lib4/all/ant/1.9.7-apama1/bin/ant -Dpython.executable=/users/ukcam/bsp/python-custom/bin/python -Depydoc.executable=/users/ukcam/bsp/epydoc.py deploy.bdist_wheel

PYTHONPATH=/users/ukcam/bsp/pysys  PYTHONHOME=/tools/linuxx86_64/python-3.3.5 /tools/linuxx86_64/python-3.3.5/bin/python3 /users/ukcam/bsp/pysys/pysys-dist/scripts/pysys.py

PYTHONPATH=/users/ukcam/bsp/pysys-trunk /users/ukcam/bsp/pysys-trunk/pysys-dist/scripts/pysys.py


PYTHONPATH=/users/ukcam/bsp/pysys-trunk PYTHONHOME=/tools/linuxx86_64/python-3.3.5 /tools/linuxx86_64/python-3.3.5/bin/python3 /users/ukcam/bsp/pysys-trunk/pysys-dist/scripts/pysys.py

- PYTHONPATH=/users/ukcam/bsp/pysys python /users/ukcam/bsp/pysys/pysys-dist/scripts/pysys.py run -c 2 Fibonacci_test_005


class ProcessMonitorKeys(Enum):
	CPU_PER_CORE = 'CPU % of each core' '% CPU core' # average for each core 100%=using 1 full core
	CPU_ALL_CORES =  = 'CPU % of all cores' '% CPU all cores' # total across all cores. less than 100%
	CPU_NORMALIZED = '% CPU/N'

TSVMonitorHandler(columns=[], header
	DEFAULT_COLUMNS = [...]

TabSeparatedValuesMonitorOutputter
	file cna be a string or a stream

startProcessMonitor(monitor)


% per core (means multiplying per core by number of cores). e.g. 100%
per total


% utilization of each core
/core

% utilization of total i.e. all cores



https://stackoverflow.com/questions/31472956/pysys-how-to-run-only-the-validate-portion-of-a-test
PySys v1.1.1+ has a --validateOnly command line option which does exactly what you suggest - it skips the execute method and just runs validate. Assumes you aren't running with --purge (which I imagine is a safe assumption for this use case).  




---




def walk_longPathSafe(path, **kwargs):
	re_encode = locale.getpreferredencoding() if (PY2 and isinstance(path, str)) else None
		
	for root, dirs, files in os.walk(toLongPathSafe(path), **kwargs):
		root = fromLongPathSafe(path)
		if re_encode is not None: root = root.encode(re_encode)
		yield root, dirs, files
		

----

note sure about this:

	remove(prefix/suffix) - added in Python 3.9 anyway


	@staticmethod
	def stripPrefix(self, prefix, str): # TODO or a lsit of prefixes, startswith-style
		"""
		Utility method that removes a prefix from the specified string if present, or returns the original string if not. 
		
		For example::
		
			self.stripPrefix(self.output+os.sep, mypath)
		
		@param prefix: The prefix to remove from the specified string. 
		@param str: The string (None is also permitted).
		@returns: The value of ``str`` with ``prefix`` removed from it if present. 
		"""
		if str and prefix and str.startswith(prefix): return str[len(prefix):]
		return str
		
-X project options:
pythonCoverage=true
disableCoverage
env vars
