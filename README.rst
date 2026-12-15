===============================
aioresponses
===============================

.. image:: https://img.shields.io/pypi/v/aioresponses.svg
        :target: https://pypi.python.org/pypi/aioresponses

.. image:: https://github.com/pnuckowski/aioresponses/actions/workflows/ci.yml/badge.svg
        :target: https://github.com/pnuckowski/aioresponses/actions/workflows/ci.yml
        :alt: CI


Aioresponses is a helper to mock/fake web requests in python aiohttp package.

For *requests* module there are a lot of packages that help us with testing (eg. *httpretty*, *responses*, *requests-mock*).

When it comes to testing asynchronous HTTP requests it is a bit harder (at least at the beginning).
The purpose of this package is to provide an easy way to test asynchronous HTTP requests.

Installing
----------

.. code:: bash

    $ pip install aioresponses

Supported versions
------------------
- Python 3.10+
- aiohttp>=3.8,<4.0

Usage
--------

To mock out HTTP request use *aioresponses* as a method decorator or as a context manager.

Response *status* code, *body*, *payload* (for json response) and *headers* can be mocked.

Supported HTTP methods: **GET**, **POST**, **PUT**, **PATCH**, **DELETE** and **OPTIONS**.

.. code:: python

    import aiohttp
    from aioresponses import aioresponses

    @aioresponses()
    async def test_request(mocked):
        mocked.get('http://example.com', status=200, body='test')
        async with aiohttp.ClientSession() as session:
            resp = await session.get('http://example.com')

            assert resp.status == 200
            mocked.assert_called_once_with('http://example.com')

The examples are coroutines, so they need a test runner that supports them, e.g.
``unittest.IsolatedAsyncioTestCase`` or *pytest* with the *pytest-asyncio* plugin.

.. note::

    *pytest* treats every test argument without a default value as a fixture, so
    the decorated functions shown here fail there with ``fixture 'mocked' not found``
    (this does not affect ``unittest.TestCase`` methods).
    With *pytest*, use the fixture shown at the end of this section or the context
    manager. To keep the decorator, name the argument and give it a default value:
    ``@aioresponses(param='mocked')`` with ``async def test_request(mocked=None)``.

for convenience use *payload* argument to mock out json response. Example below.

**as a context manager**

.. code:: python

    import aiohttp
    from aioresponses import aioresponses

    async def test_ctx():
        async with aiohttp.ClientSession() as session:
            with aioresponses() as m:
                m.get('http://test.example.com', payload=dict(foo='bar'))

                resp = await session.get('http://test.example.com')
                data = await resp.json()

                assert dict(foo='bar') == data
                m.assert_called_once_with('http://test.example.com')

**aioresponses allows to mock out any HTTP headers**

.. code:: python

    import aiohttp
    from aioresponses import aioresponses

    @aioresponses()
    async def test_http_headers(m):
        m.post(
            'http://example.com',
            payload=dict(),
            headers=dict(connection='keep-alive'),
        )

        async with aiohttp.ClientSession() as session:
            resp = await session.post('http://example.com')

            # note that we pass 'connection' but get 'Connection' (capitalized)
            # under the neath `multidict` is used to work with HTTP headers
            assert resp.headers['Connection'] == 'keep-alive'
            m.assert_called_once_with('http://example.com', method='POST')

**allows to register different responses for the same url**

.. code:: python

    import aiohttp
    from aioresponses import aioresponses

    @aioresponses()
    async def test_multiple_responses(m):
        m.get('http://example.com', status=500)
        m.get('http://example.com', status=200)

        async with aiohttp.ClientSession() as session:
            resp1 = await session.get('http://example.com')
            resp2 = await session.get('http://example.com')

            assert resp1.status == 500
            assert resp2.status == 200


**Repeat response for the same url**  

E.g. for cases where you want to test retrying mechanisms.

- By default, ``repeat=False`` means the response is not repeated (``repeat=1`` does the same).
- Use ``repeat=n`` to repeat a response n times.
- Use ``repeat=True`` to repeat a response indefinitely.

.. code:: python

    import aiohttp
    from aioresponses import aioresponses

    @aioresponses()
    async def test_multiple_responses(m):
        m.get('http://example.com', status=500, repeat=2)
        m.get('http://example.com', status=200)  # will take effect after two preceding calls

        async with aiohttp.ClientSession() as session:
            resp1 = await session.get('http://example.com')
            resp2 = await session.get('http://example.com')
            resp3 = await session.get('http://example.com')

            assert resp1.status == 500
            assert resp2.status == 500
            assert resp3.status == 200


**match URLs with regular expressions**

.. code:: python

    import aiohttp
    import re
    from aioresponses import aioresponses

    @aioresponses()
    async def test_regexp_example(m):
        pattern = re.compile(r'^http://example\.com/api\?foo=.*$')
        m.get(pattern, status=200)

        async with aiohttp.ClientSession() as session:
            resp = await session.get('http://example.com/api?foo=bar')

            assert resp.status == 200

**allows to make redirects responses**

.. code:: python

    import aiohttp
    from aioresponses import aioresponses

    @aioresponses()
    async def test_redirect_example(m):
        async with aiohttp.ClientSession() as session:

            # absolute urls are supported
            m.get(
                'http://example.com/',
                headers={'Location': 'http://another.com/'},
                status=307
            )
            m.get('http://another.com/')

            resp = await session.get('http://example.com/', allow_redirects=True)
            assert str(resp.url) == 'http://another.com/'

            # and also relative
            m.get(
                'http://example.com/',
                headers={'Location': '/test'},
                status=307
            )
            m.get('http://example.com/test')

            resp = await session.get('http://example.com/', allow_redirects=True)
            assert str(resp.url) == 'http://example.com/test'

The redirect target has to be mocked as well, for the method used after the redirect.
As in *aiohttp*, 307 and 308 keep the original method (a redirected POST needs
``m.post(...)`` for the target), 301 and 302 change only POST to GET, and 303 changes
the method to GET (except for HEAD).

**allows to passthrough to a specified list of servers**

.. code:: python

    import aiohttp
    from aioresponses import aioresponses

    @aioresponses(passthrough=['http://backend'])
    async def test_passthrough(m):
        async with aiohttp.ClientSession() as session:
            # this will actually perform a request
            resp = await session.get('http://backend/api')

**also you can passthrough all requests except specified by mocking object**

.. code:: python

    import aiohttp
    from aioresponses import aioresponses

    @aioresponses(passthrough_unmatched=True)
    async def test_passthrough_unmatched(m):
        url = 'https://httpbin.org/get'
        m.get(url, status=200)
        async with aiohttp.ClientSession() as session:
            # this will actually perform a request
            resp = await session.get('http://backend/api')
            # this will not perform a request and resp2.status will return 200
            resp2 = await session.get(url)

**aioresponses allows to throw an exception**

.. code:: python

    from aiohttp import ClientSession
    from aiohttp.http_exceptions import HttpProcessingError
    from aioresponses import aioresponses

    @aioresponses()
    async def test_how_to_throw_an_exception(m):
        m.get('http://example.com/api', exception=HttpProcessingError(message='test'))

        async with ClientSession() as session:
            try:
                await session.get('http://example.com/api')
            except HttpProcessingError as exc:
                assert exc.message == 'test'
            else:
                raise AssertionError('exception was not raised')


**aioresponses allows to use callbacks to provide dynamic responses**

.. code:: python

    import aiohttp
    from aioresponses import CallbackResult, aioresponses

    def callback(url, **kwargs):
        return CallbackResult(status=418)

    @aioresponses()
    async def test_callback(m):
        m.get('http://example.com', callback=callback)

        async with aiohttp.ClientSession() as session:
            resp = await session.get('http://example.com')

            assert resp.status == 418


**aioresponses can be used in a pytest fixture**

.. code:: python

    import aiohttp
    import pytest
    from aioresponses import aioresponses

    @pytest.fixture
    def mock_aioresponse():
        with aioresponses() as m:
            yield m

    async def test_with_fixture(mock_aioresponse):
        mock_aioresponse.get('http://example.com', status=200)

        async with aiohttp.ClientSession() as session:
            resp = await session.get('http://example.com')

            assert resp.status == 200


Features
--------
* Easy to mock out HTTP requests made by *aiohttp.ClientSession*


License
-------
* Free software: MIT license

Credits
-------

This package was created with Cookiecutter_ and the `audreyr/cookiecutter-pypackage`_ project template.

.. _Cookiecutter: https://github.com/audreyr/cookiecutter
.. _`audreyr/cookiecutter-pypackage`: https://github.com/audreyr/cookiecutter-pypackage
