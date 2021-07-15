<b>Overview</b>
The "Skip to Landmarks and Headings" extension was developed by members of the Accessible IT Group, Disability Resources and Educational Services, College of Applied Health Sciences, University of Illinois at Urbana-Champaign.

<b>Keyboard Navigation and WCAG Bypass Blocks</b>
The "Skip To" extension implements a long standing browser accessibility requirement to implement keyboard navigation to landmark regions and section headings based on the W3C WCAG Success Criteria 2.4.1 "Bypass Blocks" requirement and the W3C UAAG Requirement 9.9 "Structured Navigation". Many people with disabilities cannot use a mouse or touch pad to navigate the content of a web page and they typically rely on only using the keyboard for operating the browser.

The built-in keyboard support in browsers is limited to the Tab key to navigate to links and form controls. The "Skip To" extension adds additional keyboard support to navigate the landmark and heading structure using the keyboard, a major improvement for accessing the non-interactive content of a page.

<b>Heading Outline</b>
The "Skip To" menu includes an outline of the heading structure of a page for all users to view and use for page navigation. The outline provides a convenient way for users to get an overview the content of a page without having to scroll through the entire page.

The outline makes the actual sections and subsections of the page visible, which is often difficult to see when just viewing the graphical rendering of a portion of a web page. It also provides an easy way for web page authors to check the heading structure of their page to make sure they have properly identified the section and subsection topics on the page.

<b>Benefits to Screen Reader Users</b>
Screen readers have built-in functions to separately view the landmark regions and headings of a page, but the "Skip To" extension also provides benefit to them. By providing a unified and filtered list of the most frequently used regions and top level headings, the screen reader user has access to much shorter lists of items to read in order to get to the most important parts of the page.

<b>Keyboard Shortcuts</b>
To open the "Skip To" menu using the keyboard, press <b>alt+2</b> (<b>option+2</b> on macOS).

You can move through the menu items by pressing the following keys:
<ul>
<li><b>arrow down</b>, <b>arrow up</b>: step through the items one at a time</li>
<li><b>page down</b>, <b>page up</b>: move eight items forward or backward</li>
<li><b>home</b>, <b>end</b>: move to first or last item</li>
<li><b>m</b>: 'main' landmark</li>
<li><b>n</b>: next 'navigation' landmark</li>
<li><b>s</b>: next 'search' landmark</li>
<li><b>1</b>, <b>2</b>, <b>3</b>, <b>4</b>, <b>5</b>, <b>6</b>: next heading of that level</li>
</ul>

<b>Skip To Options</b>
The "Skip To" extension options allow the user to configure the number of heading levels used to create the headings outline. The benefit of limiting the heading levels is to make the outline shorter and easier to scan for topics of interest. There is an additional option to limit the list of headings to only those contained within the 'main' landmark region. In well structured pages, the 'main' region contains the most important information on the page; limiting headings to the 'main' region makes it easier to identify topics of interest by filtering out headings in other parts of the page.

<b>What are ARIA Landmark Regions?</b>
Many designers, developers and people browsing the web are not familiar with ARIA landmark regions, but they are a powerful way to make web pages more accessible by identifying the layout and organization of a page for users of screen readers who cannot see the graphical rendering. Many HTML elements like 'main', 'nav', 'aside', 'header' and 'footer' define landmark regions automatically. These automatic definitions requires web designers and developers to understand how to use and create landmark regions to ensure they are meaningful and useful to users of screen readers. The "Skip To" extension provides a convenient way for designers and developers see a list of landmark regions on the page.