<b>Metaboards</b> are curated, commented collections of boards with their own URL. They are useful to present and share not just a collection of notes, but a narrative on a particular set  of notes. With text in free form, images and links, the metaboard is a resource suitable for broader sharing. The boards included in each metaboard update as contributors add or remove notes, with no need to edit the metaboard itself unless the narrative changes.

Metaboards are accessible from the main menu, under `Next practices` ([direct link](https://www.sdg-innovation-commons.org/next-practices)). An example of a metaboard is [here](https://www.sdg-innovation-commons.org/next-practices).

<h2>Metaboards</h2>

At the time of writing, the web interface of the SDG Commons does not allow working with metaboards. If you want to create one, you will need to be added as a contributor to the [Commons' GitHub repo](https://github.com/UNDP-Accelerator-Labs/sdg-innovation-commons). 

Technically, metaboards are typescript files that contain all the necessary data for the Commons to render their pages. These consist of: 

1. Metadata such as the metaboard's `title`, `description` and `creatorName`.
2. A list of IDs of the `boards` to include in the metaboard.
3. A `sections` list containing the content. Content is arranged into items. Each item can have type `txt`, `list`, or `img`.

    ```javascript
    id: 'african-solutions-greentech',
    title: 'Grassroots green innovation in Africa',
    description: 'Research shows that most innovation [...]',
    creatorName: 'Alberto Cottica',
    mainImage: '/images/bg-ags.jpg',
    sections: [
       {
          items: [
             {
                type: 'txt',
                txt: 'Some text'
                },
             {
                type: 'img',
                src: 'images/bg-ags.jpg'
                }
             ],
          boards: [
		448,
		[...]
	           ],
          }
    ```

Simple HTML tags (but not Markdown ones) are supported in the `txt` and `list` sections.

## Committing metaboards to the SDG Commons

Given the lack of a dedicated interface, the only way to add metaboards to the SDG Commons is through GitHub. Editing Typescript files is simple and intuitive even for curators with no computer science background. Nevertheless, curators need to embrace the workflow typical of collaborative software projects. In this case: 

1. Before creating a new metaboard, ask for access to the repository as a contributor and create a new branch. 
2. Add a new Typescript file that will host the content of the metaboard. The easiest way is to duplicate and rename an existing file. They are found in the directory `app/lib/data/collection/tempData`.
3. Update `app/lib/data/collection/index.ts`. If your metaboard file is called `my_metaboard.ts`, then add to the `index.ts` the following line:
```javascript
import { collection as myMetaboard } from './my_metaboard';
```
4. Add an image that will represent your metaboard, as an SVG file. It should be placed in the `public/images` folder, and called in the `mainImage`field from the Typescript file. 
5. Edit the typescript file to your heart's content. In the `boards` section, add the IDs of the boards you have created.
6. Save, commit and push (often!) to your branch.
7. When you are satisfied, create a pull request for your branch into the main one. Changes to your metaboard will only be visible when the pull request is accepted.