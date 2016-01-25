pip 8 is out—and with it, my new [peep-equivalent hash verification support](https://pip.readthedocs.org/en/stable/reference/pip_install/#hash-checking-mode). This brings myriad improvements, including support for caching, detection of unhashed dependencies (no more `--no-deps`), and better handling of errors and corner cases. This also marks the deprecation of peep, so it's time to start planning your transition.

If you use pretend servers and just blow them away with every deploy, your job is easy. Otherwise, here's a way to do it without race conditions:

1. Upgrade your projects to the newly released [peep 3.0](https://pypi.python.org/pypi/peep/) (which adds compatibility with pip 8, thanks to Ed Morley).
2. Upgrade your servers to pip 8. (No privs on your server? Try [pipstrap](https://github.com/erikrose/pipstrap)!)
3. Atomically, switch the format of your requirements files using `peep port` (in peep 2.5 and later), and start calling pip instead of peep from your deploy script.
4. Delete peep from your project.

That's all you really need to know.

Here are some before-and-after examples to save you digging through readmes:

<table>
    <tr>
        <th>
            peep
        </th>
        <th>
            pip 8
        </th>
    </tr>
    <tr valign="top">
        <td>
            <pre>peep install -r requirements.txt</pre>
        </td>
        <td>
            <pre>pip install --require-hashes -r requirements.txt</pre>

(<code>--require-hashes</code> will turn on by default if you have any hashes in your requirements file, but it's safer to say it if you're writing a deploy script.)
        </td>
    </tr>
    <tr>
        <td>
            <pre>peep hash SomePackage-1.2.3.tar.gz</pre>
        </td>
        <td>
            <pre>pip hash SomePackage-1.2.3.tar.gz</pre>
        </td>
    </tr>
    <tr valign="top">
        <td>
<pre># sha256: L9XU_-gfdi3So-WEctaQoNu6N2Z3ZQYAOu4-16qor-8
# sha256: qF4YU3XbdcEJ-Z7N49VUFfA15waKgiUs9PFsZnrDj0k
Flask==0.9</pre>
        </td>
        <td>
<pre>Flask==0.9 \
    --hash=sha256:2fd5d4ffe81f762dd2a3e58472d690a0dbba3766776506003aee3ed7aaa8afef \
    --hash=sha256:a85e185375db75c109f99ecde3d55415f035e7068a82252cf4f16c667ac38f49</pre>

            (Run <code>peep port requirements.txt</code> to get that for free. Beware that comments and URLs don't make it through, so you'll have to polish up by hand.)
        </td>
    </tr>
</table>

I'm really looking forward to not having peep break every time a new pip comes out, and being able to hash-verify Heroku deploys will be pretty sweet, too. Happy hashing!

Erik

P.S. Many thanks to jezdez and dstufft for their generous reviews and support!