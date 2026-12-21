<p align="center"><img src="logo.svg" alt="ModelTeX-grafcet logo" width="440"></p>

# ModelTeX-grafcet

**Status:** In development (`v0.1.0-dev`)

`modeltex-grafcet` is a LaTeX/TikZ package in the [ModelTeX](https://xexeo.github.io/ModelTeX/) family for **IEC 60848 GRAFCET** (Sequential Function Charts for industrial automation and logic controllers), built over `modeltex-base` (OMG Diagram Definition 1.1).

## Planned Scope

1. **Steps & Actions**: Initial Step (double square), Normal Step (square), Macro-Step (top/bottom horizontal bars), Enclosing Step, and attached Action rectangles (continuous, conditional, stored/event-driven, delayed/time-limited).
2. **Transitions & Directed Links**: Horizontal transition bars with receptivity expressions, upward/downward directed links, and feedback loops.
3. **Divergences & Convergences**: Simultaneous (AND) divergence/convergence double horizontal bars, and Selection (OR) divergence/convergence single horizontal bars.
4. **Academic Print Support**: Strict `[monochrome]` pure black-and-white mode and dual-engine compatibility (`pdfLaTeX` & `LuaLaTeX`).

## Documentation

- Website (EN): https://xexeo.github.io/ModelTeX-grafcet/
- Website (PT-BR): https://xexeo.github.io/ModelTeX-grafcet/pt/

## Author & License

Geraldo Xexéo — Programa de Engenharia de Sistemas e Computação, COPPE, Universidade Federal do Rio de Janeiro.
Distributed under the LaTeX Project Public License (LPPL) 1.3c.
