<b>Metaboards</b> are curated, commented collections of boards with their own URL. They are useful to present and share not just a collection of notes, but a narrative on a particular set  of notes. With text in free form, images and links, the metaboard is a resource suitable for broader sharing. The boards included in each metaboard update as contributors add or remove notes, with no need to edit the metaboard itself unless the narrative changes.

Metaboards are accessible from the main menu, under `Next practices` ([direct link](https://www.sdg-innovation-commons.org/next-practices)). An example of a metaboard is [here](https://www.sdg-innovation-commons.org/next-practices).

<h2>Creating and editing metaboards</h2>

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
             ]
          }
    ```

Simple HTML tags (but not Markdown ones) are supported in the `txt` and `list` sections.