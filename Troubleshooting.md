# Failed clones

If "install git" is not enough to fix your problem, Please [submit an issue](https://github.com/so-dang-cool/crozbi/issues)
and include as much detail as possible. How to reproduce a failure, what operating system
is being used, or error messages are all very useful information.

# Failed `zig build`

## Zig version

The most common issue before Zig stabilizes at 1.0 will be the version of Zig required
to build a project. A failed build due to the version of Zig will usually results in
an error while trying to build the `build.zig` executable.

> TODO: Find or write an article or tool for  determining the version of Zig based on
`build.zig` contents.

To quickly and temporarily change versions of Zig, consider managing versions with
[mise](https://github.com/jdxcode/mise).

For example if a project requires Zig 0.10.1 but you

```
mise use zig@0.10.1
crozbi booniepepper/findup
```

Similar things can be done with other Zig version managers.

## HEAD of the project is not stable

Sometimes the "HEAD," or the most recent commit, of a repository is not a buildable
commit. That's just what happens when people are working on it! In this case, it's
possible to manually fiddle with repositories.

If you think the project owner might not know, send them an issue. If there's an
alternative way to install the project that is documented, consider using that
instead.

## Missing dependencies

Try installing them! Hopefully the project owner has left some details on their
requirements for building. Check their README.

# Manually fiddling with crozbi repositories

If for some reason you need to fiddle with a crozbi repository, you can jump to them
quickly with:

```
cd "$(crozbi home)"
```

From here you are on your own, but you may want to do something like navigate to a
repository clone and initialize submodules, perform a non-standard build, or make
some temporary patch to the source.
