![Mindmap](https://github.com/zsChamplain/Capstone/blob/master/mindmap.png)

[Mindmup source code](https://github.com/zsChamplain/Capstone/blob/master/mindmap.mup)

[Mindmup Google Drive](https://drive.google.com/file/d/1I8hZqncTUFMNmzYKrpRAnXkgHXcxU46T/view?usp=sharing)

* Programming language
	* Design
		* Language design research
			* Champlain library

				Books on paradigms (procedural, functional, OOP, etc.).
			* Experts

				Writings of experts like standardization comity members & designers like Edsger Dijkstra and Niklaus Wirth.
		* Language description

			What the language would actually look like.
			* BNF

				Context-free language description in a specialized syntax form like BNF, EBNF, ABNF, etc..
			* CDL3

				Compiler Description Language (or similar lexer generator) program to read actual source code and potentially check for validity, but not actually compile to machine code.
		* Explanation

			Covers how the language works, as well as the merits of this language, and why one may wish to choose it for a project over some other languages. Also, if I can do at least some of the implementation phase, there would be notes from that as well about what worked and why some things didn't. This would also include code samples that would either actually compile or should theoretically do so depending on whether or not a compiler is made.
	* Implementation
		* Compiler

			Steps regarding how the compiler would be written.
			* C++

				I am taking a class in it now.
			* Compiler design

				Some of the same experts who worked in language design also worked in compiler design, relating back the the research component.
			* GitLab

				Many Open Source projects host their code on GitLab.
			* CMake

				CMake might be a good tool for building a C++ project like this, but as I have barely used Make it might be a learning curve.
			* LLVM

				Library for making compilers for various platforms, which I have already researched somewhat. It has a tutorial wherein learners make a compiler for a primitive language, teaching the basics involved.
		* Building and packaging

			Steps regarding how the compiler would be built for and distributed to multiple platforms.
			* Linux

				I develop on Linux, so it is the primary platform. Of the following solutions, AppImage is the most practical for the duration of the Capstone.
				* AppImage

					The easiest way to build for Linux, but does not provide installed package or easy updates without downloading new version manually. For my project it should be sufficient, however.
				* Flatpak

					Instead of packaging for each distro separately, this sandboxed solution provides added security and cross-distro distribution of the compiler, but I know almost nothing else about it yet.
				* OpenBuildService

					build.opensuse.org offers building of source for multiple Linux distros for users to then easily download native packages for their distro. I do not know how this works with CMAKE.
			* Nix package manager

				A general package manager for any POSIX-compliant Unix-like OS which distributes source to compile on systems during installation, and sometimes pre-compiled binaries.
			* Windows 10
				* MSYS2

					Inkscape uses MSYS2, which I may be able to learn enough about to build on Windows.
			* MacOS

				I currently have no plans to add support for this platform at this time, and have no idea how I would go about building it, nor do I own a system running this platform with which to do the building and testing on.
		* Editor support

			I consider this out-of-scope for the Capstone, and would only be something for me to consider later on.
			* Vim

				I might be able to write a vimscript for syntax highlighting.
