# Frequently Asked Questions, with answers

If you would like to contribute a question (and/or answer) to this list, or if you have suggestions about improvements to an existing ansewr, please use the [FAQ Discussion topic](https://github.com/rdkit/rdkit/discussions/categories/faq). We will migrate questions and answers from there to this list.

## Reading molecules

### Explicit valence for atom ... is greater than permitted.
Here's an example of what this looks like:
```
>>> m = Chem.MolFromSmiles('CN(C)(C)C')
[07:52:08] Explicit valence for atom # 1 N, 4, is greater than permitted
```
When you read in a molecule the RDKit, by default, does a lot of preprocessing - called sanitization - to perceive chemistry and detect errors. The documentation has a [detailed description of this](https://www.rdkit.org/docs/RDKit_Book.html#molecular-sanitization).

One of the checks which is performed by default is to make sure that all of the atoms in the molecule have valence states which make chemical sense. If there's an atom with a chemically unreasonable valence state (like the four-coordinate neutral N in the example above), then an error is reported and the molecule is rejected: `MolFromSmiles()` returns `None` instead of a molecule.

Since these are generally the result of errors in the input, the best solution is usually to fix the input structure. So, for the example above, I can just add the positive charge that I forgot:
```
>>> m = Chem.MolFromSmiles('C[N+](C)(C)C')
>>> m.GetNumAtoms()
5
```

For the cases where you actually want to read in molecules with odd valences, you can disable sanitization:
```
>>> m = Chem.MolFromSmiles('CN(C)(C)C',sanitize=False)
>>> m.GetNumAtoms()
5
```
Note that when you do this, no chemistry perception is done and many other RDKit functions will not work properly with the molecule. The solution to this is to do partial sanitization, an advanced topic which is beyond the scope of this FAQ.
