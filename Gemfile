source "https://rubygems.org"

# lutaml 0.12.58 loads its bundled model engine with require_relative, which
# collides with the lutaml-model gem still installed by the metanorma 2.5 stack
# (FormatRegistry.register: unknown keyword: :lml_export); pin until fixed.
gem "lutaml", "~> 0.12.20", "< 0.12.58"
gem "metanorma"
gem "metanorma-cli"
gem "metanorma-plugin-lutaml", "~> 0.7", ">= 0.7.55"
gem "metanorma-standoc", "~> 3.5", ">= 3.5.1"
gem "metanorma-utils", "~> 2.0", ">= 2.0.8"
# 1.0.17 emits SVG lengthAdjust on <g>, rejected by the scoped Metanorma profile.
gem "metanorma-plugin-plantuml", "= 1.0.15"

# PlantUML attribute compatibility; pin until the fix is released.
gem "svg_conform", github: "claricle/svg_conform", ref: "7e4c8cb1326b3850b50bb47ae63257076078ca88"

# Parse generated HTML IDs and links without matching data attributes or code examples.
gem "nokogiri"

# Linked-SVG pixel sizing; pin until the fix is released.
gem "metanorma-cc", github: "metanorma/metanorma-cc", ref: "42c77bf2514e37d714aed48d44c1b9b9a2011bc5"
