#!/bin/sh

if git diff -G "[^\/\/](dd\(|info\()" | grep -q dd >/dev/null 2>&1

then
	cat <<\EOF
Error: Commit consist dd/info debug statement.
Check again.

EOF
git diff -G "[^\/\/](dd\(|info\()"
	exit 1
fi

