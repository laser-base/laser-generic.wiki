Some notes on finally getting a monolithic (though laser-generic only) PDF of the docs as an input to JENNER-IC.

**Note: THIS WAS HARD.**

# Solution that finally worked

- Sphinx! We couldn't get a mkdocs-based solution to build and render correctly, but it seems we can convert (human-authored) MD files on the fly to RST and then do an RST-based Sphinx build, including autogeneration of API reference from static files, and conversion of notebooks to RST.

- We are not including laser-core docs in this build. This makes some intractable problems go away. It's easy to include the laser-core PDF doc build as its own additional input to the JENNER-IC Custom GPT.

- We use a Docker image (which we build, by extending an off-the-shelf sphinx image) to get a working build environment for Sphinx PDF builds.

- Sphinx really really really wants to import packages whether they are installed or not and it's super-annoying. Right now we get a PDF build output with some errors. We might have to live with the errors.

- Docs for AI are not the same as docs for humans.

## Quick Details

Branch: https://github.com/InstituteforDiseaseModeling/laser-generic/tree/portable_doc_build_for_jenner

# Things that didn't work.
- MkDocs