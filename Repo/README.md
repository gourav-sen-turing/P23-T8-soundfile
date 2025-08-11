PySoundFile
===========

PySoundFile is an audio library based on libsndfile, CFFI and Numpy

PySoundFile can read and write sound files. File reading/writing is
supported through [libsndfile][], which is a free, cross-platform,
open-source library for reading and writing many different sampled
sound file formats that runs on many platforms including Windows, OS
X, and Unix. It is accessed through [CFFI][], which is a foreight
function interface for Python calling C code. CFFI is supported for
CPython 2.6+, 3.x and PyPy 2.0+. PySoundFile represents audio data as
NumPy arrays.

[libsndfile]: http://www.mega-nerd.com/libsndfile/
[CFFI]: http://cffi.readthedocs.org/

PySoundFile is BSD licensed.  
(c) 2013, Bastian Bechtold

Installation
------------

On the Python side, you need to have CFFI and Numpy in order to use
PySoundFile. Additionally, You need the library libsndfile installed on
your computer. On Unix, use your package manager to install libsndfile.
Then just install PySoundFile using pip or `python setup.py install`.

If you are running Windows, I recommend using [WinPython][] or some
similar distribution. This should set you up with Numpy. However, you
also need CFFI and it's dependency, PyCParser. A good place to get
these are the [Unofficial Windows Binaries for Python][pybuilds].
Having installed those, you can download the Windows installers for
PySoundFile:

[PySoundFile-0.5.0.win-amd64-py2.7](https://github.com/bastibe/PySoundFile/releases/download/0.5.0/PySoundFile-0.5.0.win-amd64-py2.7.exe)  
[PySoundFile-0.5.0.win-amd64-py3.3](https://github.com/bastibe/PySoundFile/releases/download/0.5.0/PySoundFile-0.5.0.win-amd64-py3.3.exe)  
[PySoundFile-0.5.0.win32-py2.7](https://github.com/bastibe/PySoundFile/releases/download/0.5.0/PySoundFile-0.5.0.win32-py2.7.exe)  
[PySoundFile-0.5.0.win32-py3.3](https://github.com/bastibe/PySoundFile/releases/download/0.5.0/PySoundFile-0.5.0.win32-py3.3.exe)

[WinPython]: https://code.google.com/p/winpython/
[pybuilds]: http://www.lfd.uci.edu/~gohlke/pythonlibs/

Usage
-----

Each SoundFile can either open a sound file on the disk, or a
file-like object (using `libsndfile`'s [virtual file interface][vio]).
Every sound file has a specific samplerate, data format and a set
number of channels. Each sound file can be opened in `read_mode`,
`write_mode`, or `read_write_mode`. Note that `read_write_mode` is
unsupported for some formats.

You can read and write any file that [`libsndfile`][formats] can open.
This includes Microsoft WAV, OGG, FLAC and Matlab MAT files. Different
variants of these can be built by ORing `snd_types`, `snd_subtypes`
and `snd_endians` or using the predefined formats `wave_file`,
`flac_file`, `matlab_file` and `ogg_file`. Note that specifying the
format is only necessary when writing.

If a file on disk is opened, it is kept open for as long as the
SoundFile object exists and closes automatically when it goes out of
scope. Alternatively, the SoundFile object can be used as a context
manager, which closes the file when it exits.

All data access uses frames as index. A frame is one discrete
time-step in the sound file. Every frame contains as many samples as
there are channels in the file.

[vio]: http://www.mega-nerd.com/libsndfile/api.html#open_virtual
[formats]: http://www.mega-nerd.com/libsndfile/#Features

### Read/Write Functions

Data can be written to the file using `write()`, or read from the
file using `read()`. Every read and write operation starts at a
certain position in the file. Reading N frames will change this
position by N frames as well. Alternatively, `seek()`, and
`seek_absolute()`, can be used to set the current position to a
frame index offset from the current position, the start of the file,
or the end of the file, respectively.

Here is an example for a program that reads a wave file and copies it
into an ogg-vorbis file:

```python
from pysoundfile import SoundFile

wave = SoundFile('existing_file.wav')
ogg  = SoundFile('new_file.ogg', samplerate=wave.samplerate,
                 channels=wave.channels, format=ogg_file,
                 mode=write_mode)

data = wave.read(1024)
while len(data) > 0:
    ogg.write(data)
    data = wave.read(1024)
```

### Sequence Interface

Alternatively, slices can be used to access data at arbitrary
positions in the file. If you index in two dimensions, you can select
single channels of a multi-channel file.

Here is an example of reading in a whole wave file into a NumPy array:

```python
from pysoundfile import SoundFile

wave = SoundFile('existing_file.wav')[:]
```

### Virtual IO

If you have an open file-like object, you can use something
similar to this to decode it:

```python
from io import BytesIO
from pysoundfile import SoundFile
fObj = BytesIO(open('filename.flac', 'rb').read())
flac = SoundFile(fObj, virtual_io=True)
```

Here is an example using an HTTP request:
```python
from io import BytesIO
from pysoundfile import SoundFile
import requests

fObj = BytesIO()
response = requests.get('http://www.example.com/my.flac', stream=True)
for data in response.iter_content(4096):
    if data:
        fObj.write(data)
fObj.seek(0)
flac = SoundFile(fObj, virtual_io=True)
```

### Accessing Text Data

In addition to audio data, there are a number of text fields in every
sound file. In particular, you can set a title, a copyright notice, a
software description, the artist name, a comment, a date, the album
name, a license, a tracknumber and a genre. Note however, that not all
of these fields are supported for every file format.


# Turn 1: Model A response

Based on my analysis of the code and tests, here's my understanding of what needs to be implemented:

## Analysis Summary

### Current Issues in the Code:

1. **Mode Handling is Broken**:
- The code has been modified to remove proper mode validation
- The `'r+'` mode is not properly supported (it just defaults to read-only)
- The `'w+'` mode is not supported at all
- The `'x'` and `'x+'` modes are converted to `'w'` instead of being properly handled
- Mode validation is commented out

2. **Seek Method Issues**:
- The `seek()` method has a `which` parameter that's mentioned in comments but not implemented
- The method should support unified read/write positions for file-like behavior

3. **seekable Property Issue**:
- `seekable` was changed from a method to a property, breaking the API
- Tests expect `seekable()` as a method call

4. **File Opening Issues**:
- Proper validation for arguments in read modes is commented out
- Mode handling for `'r+'` doesn't initialize write position to 0
- No proper support for exclusive creation modes (`'x'` and `'x+'`)

### Required Functionality Based on Tests:

1. **Mode Support**:
- `'r'` - read only (existing)
- `'w'` - write only (existing)
- `'r+'` - read/write mode for existing files
- `'w+'` - write/read mode (truncate file)
- `'x'` - exclusive creation, fail if file exists
- `'x+'` - exclusive creation with read/write
- Proper handling of `'b'` in mode strings

2. **Mode Validation**:
- Mode must be a string
- Mode must contain exactly one of 'r', 'w', or 'x'
- Invalid characters should raise ValueError
- Invalid combinations like 'rw' should be rejected

3. **Argument Validation**:
- For 'r' and 'r+' modes, samplerate/channels/format/subtype/endian should not be allowed (except for RAW format)
- For 'w', 'w+', 'x', 'x+' modes, samplerate and channels are required

4. **Seek Behavior**:
- Remove the `which` parameter
- Unified read/write position (like Python file objects)
- Proper position tracking for both read and write operations

5. **File Handling**:
- Support for file descriptors with proper flags
- Support for file-like objects
- Proper handling of exclusive creation mode
- `seekable()` should be a method, not a property

### Implementation Approach:

1. **First**, restore proper mode validation in `__init__`:
- Type checking for mode parameter
- Validate mode characters and combinations
- Map modes to libsndfile flags correctly

2. **Second**, implement proper mode handling:
- Map 'r+' to `SFM_RDWR`
- Support 'w+' mode with `SFM_RDWR` and file truncation
- Implement 'x' and 'x+' modes with exclusive creation

3. **Third**, fix the seek method:
- Remove the `which` parameter
- Ensure unified position for read/write

4. **Fourth**, restore seekable as a method:
- Change from property back to method

5. **Fifth**, restore argument validation:
- Check for invalid arguments in read modes
- Require samplerate/channels for write modes

6. **Sixth**, handle file opening properly:
- For 'r+' mode, set position to 0 after opening
- For 'x' modes, check file existence before opening
- Handle file descriptors with correct flags

This approach will ensure all the failing tests pass while maintaining the API compatibility expected by the tests.
