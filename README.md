### This is a playground repo for exploring converting a system from package mode into image mode (bootc).

#### Requirements from jira

1. Fundamental Feasibility
    - Is automated package→image migration technically realistic, or is this "asking for magic"?
    - What are the hard technical constraints that make this different from application containerization (e.g., RHEL→OpenShift)?

2. Architecture Approach
    - How should a tool determine base OS packages vs. container manifest packages?
      - <mark>does Inspectah solve this?</mark>
    - Is this a generic problem or customer-specific (varies by configuration)?
    - What role does the existing "inspector" prototype (Mark's tool) play?

3. Migration Workflow Design
    - Two customer types identified:
        - Type A (Toyota): "Push button" migration - run commands, reboot into image mode
        - Type B: Analyze system first, clean up, then convert
    - Can these be unified into a single workflow?
    - Does Phase 1 assessment tool [BIFROST-1097](https://redhat.atlassian.net/browse/BIFROST-905) provide the foundation for Phase 2 conversion?

4. Integration with Existing Tools
    - How does this relate to LEAPP upgrade tooling architecture?
      - <mark>look into LEAPP upgrade tooling</mark>
    - What shared primitives exist with [BIFROST-905](https://redhat.atlassian.net/browse/BIFROST-905) (Image Mode/Package Mode Coexistence)?
    - Can bootc install be made non-destructive (preserve old bootloader entries, don't remove RPMs)?

5. Upstream Community Input
    - Document findings in a bootc upstream issue for community feedback
    - Reference related upstream discussions:
      - bootc#1668 (RFC: "light" bootc mode with persistent rw overlay)
      - bootc#1656 (Add bootc uninstall - reverse path)
      - bootc#1042 (Mutable bootc operation)

#### Things to try
- Try out [inspectah](https://github.com/marrusl/inspectah)

#### Concerns
- Some users want to be able to click a button, convert the system into image mode, reboot into it without any loss of data.
- Need a way to rollback into package mode if there is a failure
  - bootloader preservation, where does previous system live (root, etc, var)?
- Complex hdd setups like RAID, LVM, or separate partitions for var, home, ...
- Does this affect other installers, anaconda, image builder, ? <mark>(I don't think so)</mark>

#### Related things
- https://github.com/marrusl/inspectah
- https://redhat.atlassian.net/browse/BIFROST-1189

