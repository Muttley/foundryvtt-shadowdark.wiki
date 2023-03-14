## Talents
Talents utilize [ActiveEffects](https://foundryvtt.com/article/active-effects/) and some behind the scene logic to simplify at least some of the most common user cases, such as Ability Score modifications.

For convenience, Roll Tables can be created with the appropriate talent choices for convenience for the players.

### Customizing Talents
In some cases, where a specific talent hasn't been provided, or that the GM/User wants to modify a talent, there needs to be some special considerations made. This is due to limitations in FoundryVTT, but may see changes at a later stage.

To be allowed to changed an ActiveEffect, the item can't be owned by an existing actor. What that means in practical terms is that you have to import the talent (see figure 1), modifying it from the Items sidebar, and then transferring modified Talent to an actor.

![Typical Ability Modifying Talent](https://user-images.githubusercontent.com/105067023/225124527-2ab75646-bc3d-4ced-ac0c-72ee09ed1a71.png)

Figure 1: Typical Ability Improvement Talent. Notice the "Import" button on top of the window.

### Custom Talent Effects
The easiest way to create custom talents, with modifications not supported by the core system is to base them off supported talents.

_Note: Custom Talent Effects are the only talents that stay in the Talent item, even after Deactivation._

To create a custom talent:
1. Import or Create a new talent item, See Figure 2.
2. Click the field just under "Talent Type(s)" and select any talent type
3. Press Save on the dialog for selecting Talent Type.
4. Click on the Edit icon, See Figure 3
5. !important! Modify the "Effect Label" field to be named something else, See Figure 4
6. Modify the "Effects" tab with any change you want to make (See [Foundry Docs](https://foundryvtt.com/article/active-effects/) for more information).

![New Custom Talent](https://user-images.githubusercontent.com/105067023/225125478-19e510cc-b267-4f0e-b3ba-b27c4aa9d4b7.png)

Figure 2

![Edit button](https://user-images.githubusercontent.com/105067023/225125959-126b1c8a-4e53-4f93-a3cb-3d17f0bb9f03.png)

Figure 3

![Change this field](https://user-images.githubusercontent.com/105067023/225125876-42da91c8-d3cb-4483-9dae-067a8ccfbeb6.png)

Figure 4


