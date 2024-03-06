<h1>FAQs Documentation</h1>
<p><strong>FAQs Creation Documentation &amp; Workflow</strong></p>
<p>This document will help explain the parts of the FAQs feature launched in July 2020, and walk through the process of creating new FAQ Categories/Landing Pages and individual FAQs.</p>
<h1>Table of Contents</h1>
<h1><strong>The Parts</strong></h1>
<p>There are three main parts, or post types, of the FAQs feature on KFF, all available via the main admin menu.</p>
<ol>
<li>FAQ Landing Pages</li>
<li>FAQ Topic</li>
<li>FAQs</li>
</ol>
<p>Below is a brief description of each. If the FAQ Landing page and Topic page have already been created, skip to <a href="about:blank#create-individual-faqs">Creating Individual FAQs</a> and start from there.</p>
<p>There are several custom Gutenberg blocks that exist to help create elements within the FAQs app. Those are noted below in each section.</p>
<p>Additional customization takes place in the sidebar. Toggle between the “cog” icon and the “form” icon (four small boxes) located at the top right of the page directly to the right of the publish and preview buttons.</p>
<h3>FAQ Landing Pages</h3>
<p>This is the top-level of the FAQs, what may be considered the &quot;category&quot;, and generates the app responsible for rendering the topics and lists of FAQs. There is an optional Featured Questions Block available to this post type.</p>
<p>The four landing pages that are available at the launch of the new FAQ app in July 2020 are:</p>
<ul>
<li>FAQs: Health Insurance Marketplace and the ACA</li>
<li>Preguntas frecuentes: mercado de seguros de salud y ACA</li>
<li>Medicare Open Enrollment FAQs</li>
<li>Preguntas frecuentes sobre la inscripción abierta de Medicare</li>
</ul>
<h3>FAQ Topic Pages</h3>
<p>This post type acts as a physical space between the FAQ Landing Pages and the individual FAQs. This post type is currently not used in any other way other than to make that connection. However, there is a FAQs By Topic List Block that can provide the ability to manually sort questions by topic.</p>
<h3>FAQs</h3>
<p>These are the FAQs themselves. FAQs are comprised of, or have the following features:</p>
<ul>
<li>The Question (Post Title)</li>
<li>The Answer (Post Content)</li>
<li>Related Questions (An automatic feature that can be overwritten using the optional Related Questions block).</li>
</ul>
<h1><strong>Starting from Scratch: Creating a New App or &quot;FAQ Category&quot;</strong></h1>
<p>In order for a new app to be created we need our three parts (above) in that order: FAQ Landing Page, Topic Page, and then FAQs.</p>
<p>After these are created, you can then go back to the Topic Page and FAQs to add additional customizations, detailed below.</p>
<h2>Create FAQ Landing Page</h2>
<ol>
<li>Visit <a href="https://www.kff.org/wp-admin/edit.php?post_type=faq-landing">https://www.kff.org/wp-admin/edit.php?post_type=faq-landing</a> or &quot;Add New FAQ Landing Page&quot; under &quot;FAQ Landing Pages&quot; in the sidebar admin menu.</li>
<li>Add a title to the post. This will be the name of our new &quot;FAQ Category&quot; as well as the name of our app. Required.</li>
<li>Add body content. This will appear below the title on the landing page and above the search field. Optional.</li>
<li>Save as a draft. Then refresh the page.</li>
<li>In the &quot;Document&quot; sidebar, we'll need to add a FAQ Category (this should be pre-populated after you refreshed the page). The FAQ Category should be the same as the FAQ Landing page title we just created. For example, if our new FAQ Landing Page title is &quot;FAQ Landing Page Test&quot; our FAQ Category will be &quot;FAQ Landing Page Test&quot;. Required.</li>
<li>Select the language for the app. Either English or Español. Required.</li>
<li>Save as draft again. You will want to go back and “Publish” the landing page after you have populated it with topics and questions.</li>
<li>You can also add a site category (i.e. Topic) and site tags. These are labeled in the document sidebar as “Categories” and “Tags.”</li>
</ol>
<h2>Create FAQ Topic Page</h2>
<ol>
<li>Visit <a href="https://www.kff.org/wp-admin/edit.php?post_type=faq-topic">https://www.kff.org/wp-admin/edit.php?post_type=faq-topic</a> or &quot;Add New FAQ Topic Page&quot; under &quot;FAQ Topics&quot; in the sidebar admin menu.</li>
<li>Add a title to the post. This will be the name of our new &quot;FAQ Topic&quot;. Required.</li>
<li>Only add a description if you want it to appear at the top of the Topic Page, above the search bar. It is recommended that you leave the description blank.</li>
<li>In the &quot;Document&quot; sidebar, in the &quot;FAQ Category&quot; section, select the FAQ Landing page that we created in the previous steps. Required.</li>
<li>Save as a draft. Then refresh the page.</li>
<li>In the &quot;Document&quot; sidebar, add a FAQ Topic in “Search FAQ Topic Terms”. This should be the FAQ Topic page we just created and saved as draft (this should be pre-populated after you refreshed the page). Required.</li>
<li>Select the language -- either English or Español. This should be the same as the FAQ Landing page selection. Required.</li>
<li>Publish.</li>
</ol>
<p>Repeat the steps above for all of the topics in your new FAQ Category.</p>
<h2>Create Individual FAQs</h2>
<ol>
<li>Visit <a href="https://www.kff.org/wp-admin/edit.php?post_type=faqs">https://www.kff.org/wp-admin/edit.php?post_type=faqs</a> and click “Add New FAQ&quot; at the top of the page.</li>
<li>Add a title to the post. This is the question of our FAQ. Required.</li>
<li>Add body content. This is considered the &quot;Answer&quot; part of the Q and A. Required.</li>
<li>Since some FAQ questions could be quite long, you can use the optional &quot;Short Title&quot; field in the &quot;Document” sidebar. If a value exists in this field, it will be used anywhere the question is shown except for the single FAQ page, which will always display the full title.</li>
<li>In the &quot;Document&quot; sidebar, add the matching FAQ Category and FAQ Topic created in the first two steps along with the matching language selected in the other two steps. All of these options are required.</li>
<li>In the &quot;Document” sidebar, you can select a translation for this post, if it has already been created. If you’re in the English question, search for a previously created Spanish version of this FAQ:</li>
</ol>
<p>| • Access the “form” icon in the sidebar
• Under “FAQ Options” type or copy the translated question into the “search for posts” field</p>

• Use the drop-down menu to find and select your translated question. |  
-- | --



<h1><strong>Additional Admin-Level Configuration &amp; Notes</strong></h1>
<ul>
<li>The disclaimer language at the bottom of the FAQs app, just above the footer can be set in the &quot;FAQ Settings&quot; page, as default language for all FAQ Landing Pages. This is accessible via &quot;Settings &gt; FAQ Settings&quot; or /wp- admin/options-general.php?page=faq_setting .
<ul>
<li>This field is plain text only, no formatting.</li>
<li>This content will display on the FAQ Landing page and the app's internal category/search results pages.</li>
<li>This can be overridden at the specific FAQ Category/Landing Page level, but if it is not, then the disclaimer language will default to the language set at this level, within Settings.</li>
</ul>
</li>
<li>FAQ Landing Pages can be viewed. This is the main app instance.</li>
<li>FAQs can be viewed. These are the individual FAQs.</li>
<li>FAQ Topic Pages cannot be viewed. They do not get used to produce content and are only previewable via the app. Topics can be viewed in the app by visiting the FAQ Landing Page and appending the following ?view=2&amp;topic= where &quot;topic&quot; is equal to the FAQ Topic Term Id.</li>
<li>FAQ Topic Terms can be viewed at /wp-admin/edit-tags.php? taxonomy=faq_topic&amp;post_type=faqs</li>
<li>FAQ Categories are listed on the first view of the homepage. The name of the category is displayed under &quot;Browse FAQs by Topic&quot; on this view. ?view=1 appended to the URL.</li>
<li>When updates are made to individual FAQs, the publish date on <a href="https://www.kff.org/wp-admin/edit.php?post_type=faq-landing">the main landing page for the FAQ set</a> should be updated as well.</li>
</ul>
<!-- notionvc: 54cd296d-caa0-40e2-b0bf-a650510e625f --># FAQs Documentation

**FAQs Creation Documentation & Workflow**

This document will help explain the parts of the FAQs feature launched in July 2020, and walk through the process of creating new FAQ Categories/Landing Pages and individual FAQs.

# Table of Contents

# **The Parts**

There are three main parts, or post types, of the FAQs feature on KFF, all available via the main admin menu.

1. FAQ Landing Pages
2. FAQ Topic
3. FAQs

Below is a brief description of each. If the FAQ Landing page and Topic page have already been created, skip to [[Creating Individual FAQs](about:blank#create-individual-faqs)](about:blank#create-individual-faqs) and start from there.

There are several custom Gutenberg blocks that exist to help create elements within the FAQs app. Those are noted below in each section.

Additional customization takes place in the sidebar. Toggle between the “cog” icon and the “form” icon (four small boxes) located at the top right of the page directly to the right of the publish and preview buttons.

### FAQ Landing Pages

This is the top-level of the FAQs, what may be considered the "category", and generates the app responsible for rendering the topics and lists of FAQs. There is an optional Featured Questions Block available to this post type.

The four landing pages that are available at the launch of the new FAQ app in July 2020 are:

- FAQs: Health Insurance Marketplace and the ACA
- Preguntas frecuentes: mercado de seguros de salud y ACA
- Medicare Open Enrollment FAQs
- Preguntas frecuentes sobre la inscripción abierta de Medicare

### FAQ Topic Pages

This post type acts as a physical space between the FAQ Landing Pages and the individual FAQs. This post type is currently not used in any other way other than to make that connection. However, there is a FAQs By Topic List Block that can provide the ability to manually sort questions by topic.

### FAQs

These are the FAQs themselves. FAQs are comprised of, or have the following features:

- The Question (Post Title)
- The Answer (Post Content)
- Related Questions (An automatic feature that can be overwritten using the optional Related Questions block).

# **Starting from Scratch: Creating a New App or "FAQ Category"**

In order for a new app to be created we need our three parts (above) in that order: FAQ Landing Page, Topic Page, and then FAQs.

After these are created, you can then go back to the Topic Page and FAQs to add additional customizations, detailed below.

## Create FAQ Landing Page

1. Visit https://www.kff.org/wp-admin/edit.php?post_type=faq-landing or "Add New FAQ Landing Page" under "FAQ Landing Pages" in the sidebar admin menu.
2. Add a title to the post. This will be the name of our new "FAQ Category" as well as the name of our app. Required.
3. Add body content. This will appear below the title on the landing page and above the search field. Optional.
4. Save as a draft. Then refresh the page.
5. In the "Document" sidebar, we'll need to add a FAQ Category (this should be pre-populated after you refreshed the page). The FAQ Category should be the same as the FAQ Landing page title we just created. For example, if our new FAQ Landing Page title is "FAQ Landing Page Test" our FAQ Category will be "FAQ Landing Page Test". Required.
6. Select the language for the app. Either English or Español. Required.
7. Save as draft again. You will want to go back and “Publish” the landing page after you have populated it with topics and questions.
8. You can also add a site category (i.e. Topic) and site tags. These are labeled in the document sidebar as “Categories” and “Tags.”

## Create FAQ Topic Page

1. Visit https://www.kff.org/wp-admin/edit.php?post_type=faq-topic or "Add New FAQ Topic Page" under "FAQ Topics" in the sidebar admin menu.
2. Add a title to the post. This will be the name of our new "FAQ Topic". Required.
3. Only add a description if you want it to appear at the top of the Topic Page, above the search bar. It is recommended that you leave the description blank.
4. In the "Document" sidebar, in the "FAQ Category" section, select the FAQ Landing page that we created in the previous steps. Required.
5. Save as a draft. Then refresh the page.
6. In the "Document" sidebar, add a FAQ Topic in “Search FAQ Topic Terms”. This should be the FAQ Topic page we just created and saved as draft (this should be pre-populated after you refreshed the page). Required.
7. Select the language -- either English or Español. This should be the same as the FAQ Landing page selection. Required.
8. Publish.

Repeat the steps above for all of the topics in your new FAQ Category.

## Create Individual FAQs

1. Visit https://www.kff.org/wp-admin/edit.php?post_type=faqs and click “Add New FAQ" at the top of the page.
2. Add a title to the post. This is the question of our FAQ. Required.
3. Add body content. This is considered the "Answer" part of the Q and A. Required.
4. Since some FAQ questions could be quite long, you can use the optional "Short Title" field in the "Document” sidebar. If a value exists in this field, it will be used anywhere the question is shown except for the single FAQ page, which will always display the full title.
5. In the "Document" sidebar, add the matching FAQ Category and FAQ Topic created in the first two steps along with the matching language selected in the other two steps. All of these options are required.
6. In the "Document” sidebar, you can select a translation for this post, if it has already been created. If you’re in the English question, search for a previously created Spanish version of this FAQ:

| • Access the “form” icon in the sidebar
• Under “FAQ Options” type or copy the translated question into the “search for posts” field
• Use the drop-down menu to find and select your translated question. |  |
| --- | --- |
1. Save as draft.
2. **IMPORTANT** – if you want to see how the FAQs appear on the topic page, you must Publish the FAQ. FAQs will not appear in the site search on [kff.org](http://kff.org/), but a published FAQ is indexed for public search engines (like Google) To ensure that your FAQ is not discoverable on public search engines until you are ready to fully publish your new FAQ set, check the “Hide from Search” option available in the forms section of the sidebar.

# **Additional Customizations, Once the FAQs and Topic Pages Have Been Created**

## **FAQ Landing Pages** – How to Add Featured Questions below the List of Topics

### Featured Questions Block

The FAQs Landing Page posts allow for a "Featured Questions" block to display a list of curated FAQs below the topics and above the footer, as a list of questions.

If no questions are added, even if the block exists, or if the block is not added, this feature will not be displayed on the associated FAQ Landing Page.

1. Add "Featured Questions" block via the inserter (+).
2. This will insert a block which allows us to add up to 4 manually curated questions.
3. Click "Add New" and search for a question in the provided field. This will, assuming the FAQ Category, FAQ Topic, and Language taxonomy terms are selected, search with those criteria in mind as to keep everything contained within the app we're creating.
4. These questions can be removed by selecting the "Trash Bin" icon, or moved up and down by selecting the "Up" or "Down" arrows respectively.
5. The individual post can be edited by clicking the "Edit Post" link once an FAQ is selected.

> Note:
> 
- Changes (especially to the title) may not be reflected immediately in the FAQ Landing Page admin, but will be reflected on the frontend or in the FAQ Landing Page admin on save and refresh.

## **FAQ Landing Pages** – How to Customize the Disclaimer Language

The disclaimer language at the bottom of the FAQ Landing Page is set at global level, for all FAQs. See more in the [[Admin section](about:blank#additional-admin-level-configuration-notes)](about:blank#additional-admin-level-configuration-notes) of this guide.

To customize the language for a specific FAQ Landing Page, edit the Landing Page and access the “form” (4 boxes icon) section of the sidebar where you’ll find a “Category Disclaimer Text” field. If empty, the disclaimer text at the global level will be shown on the front end.

## **FAQ Topic Pages** - How to Set the Order of FAQs on a Topic Page

### FAQs by Topic List Block

The FAQ Topic Pages have a custom block called "FAQ By Topic List" which provides the ability to manually sort individual FAQs for the given Topic. In order for this block to work, a category, topic, and language need to be selected in the "Document" sidebar.

1. Add "FAQ By Topic List" block via the inserter (+).
2. When added, all of the FAQs available for the FAQ Topic will be loaded.
3. With the block selected, click the "Refetch Posts" from the "Block Options" in the right sidebar to refresh that posts available there.
4. Posts can be dragged and dropped to reorder the available posts.
5. The individual post can be edited by clicking the "Edit Post" link once a FAQ is selected.

> Notes:
> 
- If additional posts are added to the Topic after the topic order is manually defined, those new posts will be appended to the end of the list on the frontend, or at the bottom of this block's results when the FAQ Topic page is refreshed.
- If "Refetch Posts" is selected, all manual ordering will be overwritten in favor of the "natural" order of FAQs for this Topic.
- This block does not allow for manually adding FAQs. FAQs are automatically added/inserted based on the selected FAQ Category, FAQ Topic, and Language of the FAQs.
- If a FAQ is associated with multiple Topics, it may not appear in the most logical order on the secondary Topic page, and may need to be dragged and reordered.

## **FAQ Topic Pages** - How to Associate Topics with Categories

If you are creating many new questions within a Topic, it will be helpful if the Topic is associated with the Category on the back-end, so that the Topic will appear at the top of the Topics list, in the “Document” sidebar. Otherwise, you may need to scroll through or search through a long list of all FAQ Topics to find the Topic for your FAQ.

1. Go to “FAQ Topic Terms” within the FAQs menu in the sidebar.
2. Search for your topic by name in the search field at the top right of the page.
3. Choose “edit.”
4. Within the drop-down menu of “Categories for Topic,” choose your Landing Page or FAQ Category name that you want to associate with this Topic.
5. You can associate a Topic with more than one FAQ Category, if relevant.
6. Click Update.

> Note:
> 
- In order for this Topic and Landing Page association to work, when you are creating your new FAQ, you must:
    1. Choose your associated FAQ Category, then save the FAQ as draft.
    2. Refresh the page, and the Topics associated with that FAQ Category should now be at the top of your list within the “Search FAQ Topic Terms” list.

## **FAQs** – How to Manually Curate Related Questions

### Related Questions Block

The FAQs pages have a custom block called "Related Questions" which provides the ability to manually add related questions which would display above the footer, below the question on the frontend.

1. Add "Related Questions" via the inserter (+).
2. Click "Add New" and search for a question in the provided field. This will, assuming the FAQ Category, FAQ Topic, and Language taxonomy terms are selected, search with those criteria in mind as to keep everything contained within the app we're creating.
3. Posts can be dragged and dropped to reorder the available posts.
4. These questions can be removed by selecting the "Trash Bin" icon, or moved up and down by selecting the "Up" or "Down" arrows respectively.
5. The individual post can be edited by clicking the "Edit Post" link once a FAQ is selected.

> Notes:
> 
- If this block is not added, or does not have any selected FAQs, the "Related Questions" block will still display on the frontend if there are questions that are in the same category, topic, language, and is not the post currently being viewed.
- These automatically curated "Related Questions" will pull a maximum of three and exclude the current post. If only 3 are selected and one of those are the current post, only two will be visible for that FAQ.
- These automatically curated "Related Questions" are queried and cached for fifteen minutes and will automatically pull new questions, so these will change every so often for the user.
- Adding this block and manually selecting FAQs will take priority over the automatically curated "Related Questions" noted above.

## **FAQs** – How to edit existing questions

Visit /wp-admin/edit.php?post_type=faqs or “FAQs” in the admin navigation panel to see the list of all existing FAQs. This will be all FAQs in all FAQ Categories and all FAQ Topics. Use the “Search FAQs” field in the top right to locate your question.

Alternatively, you can navigate on the front-end of the site to the question while logged in to WordPress and choose the “Edit FAQ” option.

Change the text as needed and “Update” the post.

## 

## **FAQs** – How to Connect Spanish Questions to their English Counterparts

Start at the English FAQ (you may also start at the Spanish FAQ if you prefer):

| • Access the “form” icon in the sidebar
• Under “FAQ Options” type or copy the translated question into the “search for posts” field
• Use the drop-down menu to find and select your translated question.
• Update the FAQ so the associated translated FAQ is saved.
• The association works both ways, so the Spanish question will now have a link to the English question. |  |
| --- | --- |

# **Additional Admin-Level Configuration & Notes**

- The disclaimer language at the bottom of the FAQs app, just above the footer can be set in the "FAQ Settings" page, as default language for all FAQ Landing Pages. This is accessible via "Settings > FAQ Settings" or /wp- admin/options-general.php?page=faq_setting .
    - This field is plain text only, no formatting.
    - This content will display on the FAQ Landing page and the app's internal category/search results pages.
    - This can be overridden at the specific FAQ Category/Landing Page level, but if it is not, then the disclaimer language will default to the language set at this level, within Settings.
- FAQ Landing Pages can be viewed. This is the main app instance.
- FAQs can be viewed. These are the individual FAQs.
- FAQ Topic Pages cannot be viewed. They do not get used to produce content and are only previewable via the app. Topics can be viewed in the app by visiting the FAQ Landing Page and appending the following ?view=2&topic= where "topic" is equal to the FAQ Topic Term Id.
- FAQ Topic Terms can be viewed at /wp-admin/edit-tags.php? taxonomy=faq_topic&post_type=faqs
- FAQ Categories are listed on the first view of the homepage. The name of the category is displayed under "Browse FAQs by Topic" on this view. ?view=1 appended to the URL.
- When updates are made to individual FAQs, the publish date on [[the main landing page for the FAQ set](https://www.kff.org/wp-admin/edit.php?post_type=faq-landing)](https://www.kff.org/wp-admin/edit.php?post_type=faq-landing) should be updated as well.