
### Meta

1. Consider rewriting mutators. Implicitly define mutation ui blocks based on next/prev links  ( and check attributes ) in the atoms. ( Instead of using arrays of atoms. )
1. Since the mirror listener generates context data, then the context could own the listener --
ex. give the context a workspace ( would need to change how mutation data is stored i think, or pass the context into those functions )
1. Revaluate using gopherjs for gblocks. Instead, consider a pure go server which responds to requests for block json, toolbox xml, etc. 

### Blockly mutator implementation

1. Determine whether mutation dom can store mutation ui names, instead of gblock names. ( To remove the dependency on mirroring. )
1. Back-port mutation dummy inputs into blockly ( to remove the need for custom mutation code. )
1. Refactor blockly to use atoms of input instead of msg#, args#, and domToMutation/mutationToDom
1. Determine if we can ignore mutation data, using sibling elements instead. ( mutation data is redundant )
1. Explore refactoring next/prev connection as special atom types as a way of unifying block connections into a single model. ( even if potentially at the expense of semantic impossibilities -- ex. blocks with outputs and next connections. )