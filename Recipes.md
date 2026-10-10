**English** | [简体中文](配方编辑)

# Recipes and workbenches

Install TACZ Workshop, KineticCore and TACZ on the client and server. Open KineticCore's configuration centre (F6 by default), then the Workshop recipe manager. Reading server data and saving changes require permission level 2.

Use **Back** at the upper left of the recipe manager. The recipe editor and workbench selector place **Back** at the lower left because their headers already contain editing and search controls. Returning uses the same navigation as before; grids and fields keep their existing positions, and saving actions work as before.

Choose an existing recipe to edit or create a new recipe with a unique ID. Select its output, output count, materials and required counts. Concrete item inputs can use NBT conditions; item-tag inputs select matching items. Custom output NBT, loaded ammunition and preinstalled attachments are available for supported output types.

Use workbench selection to choose which installed gunsmith workbenches offer the recipe. Several workbenches can be selected; green outlines mark selected entries. A disabled custom recipe retains its definition for later use.

Save changes through the manager and wait for the server result before testing crafting. A local preview does not mean that the server has accepted a change.

Recipe materials, results, recipe lists and workbench selection use native slot textures. The TACZ workbench keeps its own background, ingredients and 3D result preview. Custom content-data lists use KineticCore's checkerboard backgrounds. Static item icons must fit completely inside their slots; scrolling lists may hide items at the viewport edges.

Recipe and workbench list icons use API checkerboard slots at their original 1.0 scale. Data list and detail icons use the same scale.
