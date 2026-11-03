# GitHub Copilot Instructions for Industrialisation (Continued) Mod

## Mod Overview and Purpose

Industrialisation (Continued) is a RimWorld mod that updates and expands upon the original Industrialisation mod developed by eatKenny and duduluu. The mod adds several advanced industries and new resources to the game, enhancing gameplay and providing players with a more in-depth industrial experience. It is compatible with existing saves and other mods.

## Key Features and Systems

### New Materials
- **Concrete**
- **High-grade Steel** (requires an Electric Arc Furnace and 75 steel)
- **Copper**
- **Aluminum**

### New Buildings
- **Deep Mine** (unlimited raw materials, requires Deep Drilling research)
- **Electric Arc Furnace** (required research: Electricity)
- **Concrete Mixer**
- **Skydriller Callmaker** (used to create mining holes for the deep mine)
- **Industrial Cable** (never short circuits)
- **Industrial Battery** (never short circuits)
- **Nuclear Power Plant** (uses uranium to produce massive amounts of power, 20kW)

### New Power Systems
- **Industrial Cable**
- **Industrial Battery**
- **Nuclear Power Plant**

### New Trader Ships
- **Deep Space Mining Ship**

## Coding Patterns and Conventions

The Industrialisation mod follows standard RimWorld modding conventions, which include:
- **Class Naming**: Use PascalCase for class names.
- **Method Naming**: Use camelCase for method names.
- **XML Defs**: Use PascalCase for def names and camelCase for attributes.
- **Documentation**: Include XML comments for methods and properties.
- **Error Handling**: Ensure proper error handling and logging.

## XML Integration

The mod integrates XML definitions extensively to define new job types, recipes, thing types, and research projects. These XML files are located in the `Defs` folder and are structured according to the RimWorld XML schema.

### Example XML File

xml
<Defs>
  <JobDef>
    <defName>JobDef_Ind</defName>
    <label>Industrial Job</label>
    <description>A job related to industrial processes.</description>
    <workSpeedStat>WorkSpeedIndustrial</workSpeedStat>
  </JobDef>
</Defs>


## Harmony Patching

Harmony is used for patching vanilla RimWorld methods to add or modify functionality. The mod includes several patches for various systems to integrate new features seamlessly.

### Example Harmony Patch

csharp
using HarmonyLib;
using Verse;

namespace Industrialisation
{
    [HarmonyPatch(typeof(Building_SkydrillerCallmaker_Drilling), "Tick")]
    static class Building_SkydrillerCallmaker_Drilling_Tick_Patch
    {
        static void Postfix(Building_SkydrillerCallmaker_Drilling __instance)
        {
            // Custom logic after the vanilla Tick method
        }
    }
}


## Suggestions for Copilot

To maximize the efficiency of using GitHub Copilot in the Industrialisation mod, consider the following suggestions:
1. **Provide Context**: Always provide context and detailed comments to help Copilot understand the purpose of the code.
2. **Use Examples**: Provide examples of similar code or XML definitions to guide Copilot.
3. **Review and Refine**: After generating code, review and refine it to ensure it aligns with the mod's coding conventions and functionality.
4. **Testing**: Test generated code thoroughly to ensure it works as expected and does not introduce bugs.

## License

- **Source Code**: MIT License
- **Artwork**: CC BY-SA 4.0

## Support

For mod support, use the Discord channel for error reporting. Always provide logs using the Log Uploader when reporting errors. If you find a solution to a problem, post it to the GitHub repository. Use RimSort to sort your mods for better compatibility.

## Tags

- Electricity
- Advanced Materials

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- When mentioning SonarQube issues, automatically use the SonarQube MCP service to fetch and address issues instead of making inferred fixes without querying SonarQube first.
- When mentioning the rimworld log, automatically use the Rimworld MCP service to fetch the log.

