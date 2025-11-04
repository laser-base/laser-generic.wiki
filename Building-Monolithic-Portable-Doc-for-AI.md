Some notes on finally getting a monolithic (though laser-generic only) PDF of the docs as an input to JENNER-IC.

**Note: THIS WAS HARD.**

# Solution that finally worked

- Sphinx! We couldn't get a mkdocs-based solution to build and render correctly, but it seems we can convert (human-authored) MD files on the fly to RST and then do an RST-based Sphinx build, including autogeneration of API reference from static files, and conversion of notebooks to RST.

- We are not include laser-core docs in this build. This makes some intractable problems go away. It's easy to include the laser-core PDF doc build as its own additional input to the JENNER-IC Custom GPT.

## Quick Details

Branch: https://github.com/InstituteforDiseaseModeling/laser-generic/tree/portable_doc_build_for_jenner

# Things that didn't work.
- MkDocs