# ruvox Homebrew tap and Scoop bucket

The ruvox installer CLI (`ruvox`): install ruvox on a Kubernetes cluster from
macOS or Windows, then `status`, `upgrade`, `versions`, `rollback`, `doctor`.

With Node.js 18.17+ (macOS, Windows, Linux):

    npm install -g ruvox

Without Node.js, use a package manager that brings it.

macOS (or Linux with Homebrew):

    brew install ruvox-app/tap/ruvox

Windows:

    scoop bucket add ruvox https://github.com/ruvox-app/homebrew-tap
    scoop install ruvox/ruvox

Both install the same npm package, and Node.js with it.

The files here are generated on each ruvox release; changes made here are
overwritten.
