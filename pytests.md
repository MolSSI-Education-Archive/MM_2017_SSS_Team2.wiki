Pytest basic commands

Install pytests

`conda install -c anaconda pytest`


Pytests example 1:  test using `try`

`def test_verbose_raises():

    try:

        raise ValueError('I am a graceful failure')

    except ValueError:

        assert True, 'what a graceful failure!'

    except:

        assert False, 'this is not the graceful failure you were looking for'

    else:

        assert False, 'success is just another form of failure



Testing pytest

`py.test test_whaterver.py`

Stopping after the first (or N) failures:

`pytest -x            # stop after first failure

` pytest --maxfail=2    # stop after two failures`

Calling pytest from python

`python -m pytest -q test_sample.py`

To show list of slowest 10 steps in the run

`py.test --durations=10`


for more commands and examples please visit: https://media.readthedocs.org/pdf/pytest/latest/pytest.pdf 


