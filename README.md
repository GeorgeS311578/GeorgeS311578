# Hi, I'm George Andres Sanchez Pozo

I'm a software developer who builds code-analysis tools and contributes to open
source through reproducible bug reports, focused fixes, and regression tests.

## Merged pull requests

- I fixed depreciation handling in the fast **OSeMOSYS GNU MathProg**
  formulation and added regression tests for both methods across all three
  formulations. I also fixed a syntax error in the short formulation.
  [Depreciation fix #112](https://github.com/OSeMOSYS/OSeMOSYS_GNU_MathProg/pull/112)
  · [Syntax fix #111](https://github.com/OSeMOSYS/OSeMOSYS_GNU_MathProg/pull/111)
- In **HinetPy**, I improved the error messages for date parsing so they
  include the original input. I also added a warning when a channel has no
  data and an existing SAC file may be stale.
  [Date parsing messages #151](https://github.com/seisman/HinetPy/pull/151)
  · [Stale SAC warning #154](https://github.com/seisman/HinetPy/pull/154)

## Bug reports and proposed fixes

- In **FastAPI**, I reported and traced invalid JSON in SSE and JSONL streams
  to the serialization of non-finite floats. The FastAPI team fixed it in
  version 0.143.3. [Bug report #16489](https://github.com/fastapi/fastapi/discussions/16489)
  · [Upstream fix #16509](https://github.com/fastapi/fastapi/pull/16509)
  · [Release 0.143.3](https://github.com/fastapi/fastapi/releases/tag/0.143.3)
- In **Medusa**, I reported invalid amounts accepted by currency rounding and
  a type error in payment webhook handling for non-string providers.
  [Currency rounding #16977](https://github.com/medusajs/medusa/issues/16977)
  · [Webhook provider #16978](https://github.com/medusajs/medusa/issues/16978)
- I proposed fixes for the annual energy balance in **OSeMOSYS PuLP** and
  the trade balance in **OSeMOSYS GAMS**.
  [PuLP #25](https://github.com/OSeMOSYS/OSeMOSYS_PuLP/pull/25)
  · [GAMS #2](https://github.com/OSeMOSYS/OSeMOSYS_GAMS/pull/2)

## Tech stack

`Python` · `TypeScript` · `Node.js` · `SQLite` · `AST-based static analysis`
