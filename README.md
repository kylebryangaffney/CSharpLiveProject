# CSharpLiveProject
# C# and .NET Live Project (The Tech Academy)

## Project Overview
__Role__: Full-Stack Developer
__Tech Stack__: .NET, C#, JavaScript, HTML/CSS, Entity Framework

For this project, I joined a development team building a content management system (CMS) for a theater company. The site needs to help non-technical staff to manage their website's content with ease. My area of responsibility was the Rental section of the site, specifically the Rental History and Rental Photo features. My contributions spanned both the front end and back end. I redesigned the UI to align with the project's updated design specifications, and implemented database interactions using ASP.NET MVC and Entity Framework to support full CRUD functionality for rental records and photo uploads. Throughout, the guiding priorities were a smooth user experience, clean and efficient code, and a maintainable architecture for the team going forward.

This was my second software development project in a team environment, and within a formal Agile Scrum workflow. The team operated through daily standups, sprint retrospectives, and user stories maintained in Azure DevOps. This provided consistent structure and visibility across the project. Each developer, myself included, was responsible for working in isolated Git branches and keeping Azure DevOps up to date daily. The work flow ensured the our progress remained transparent and conflicts were minimized.



## Language: C#
-__Framework__: ASP.NET Core MVC, Entity Framework Core
-__Frontend__: Razor (CSHTML), JavaScript, CSS, Bootstrap
-__Data__: JSON
-__Version Control__: Git
-__Project Management__: Azure DevOps


## Key Features
-Data Sorting: Theater professionals are defined by their commitment to the craft. They contribute everything they have available, on tight schedules and tighter budgets. With that in mind, my work needed to respect the user's time before and after all else. I implemented client-side sorting and search functionality across both the Rental History and Rental Photo sections, allowing users to quickly locate what they need with minimal friction.

- Normalized Data Storage and Retrieval : Beyond standard CRUD operations, the most significant technical challenges came from implementing image upload and storage. I needed to convert uploaded files to byte arrays for database persistence and retrieving them for display.

- Working With A UI Designer:  I also needed to build out Javascript-driven user interactions to meet the project's UI specifications. Much of the problem-solving on my end centered on leveraging Bootstrap and Razor syntax effectively to match the designer's vision, which pushed me to develop a much deeper understanding of both tools than I had coming in.  

## User Stories

1. [Rental History: Entity Model & CRUD Setup](#rental-history-entity-model--crud-setup)
2. [Rental History: Create & Edit Pages](#style-create-and-edit-pages)
3. [Rental History: Index Page](#rental-history-index-page)
4. [Rental History: Index Page Sorting](#rental-history-index-page-sorting)
5. [Rental Photo: Entity Model](#rental-photo-entity-model)
6. [Rental Photo: Photo Storage & Retrieval](#rental-photo-photo-storage--retrieval)
7. [Rental Photo: Create & Edit Pages](#rental-photo-create--edit-pages)
8. [Rental Photo: Index Page](#rental-photo-index-page)
9. [Rental Photo: Index Page Search Feature](#rental-photo-index-page-search-feature)
10. [Debugging & Cleanup](#bugfix)


### Rental History: Entity Model & CRUD Setup

Before writing any code, I made sure to read through all of the related user stories and review the design specs in full — a lesson I had learned the hard way on previous work. Planning ahead paid off here: once the model was defined, Entity Framework Core's migration and update workflow made scaffolding the rest of the CRUD structure straightforward.
![Rental History: Entity Model & CRUD Setup]

### Model Creation

The RentalHistory model is intentionally lean, because I need to respect the user's time. The three properties capture everything needed to track whether a rental item was damaged, describe the damage, or add notes about the item itself. The [Display] annotations ensure that Razor-generated form labels are user-friendly rather than exposing raw property names.
```c#

namespace TheatreCMS3.Models
{
    public class RentalHistory
    {
        // Primary key — EF Core uses this to uniquely identify each record
        public int RentalHistoryId { get; set; }

        // Drives conditional UI logic — determines whether damage fields are shown
        [Display(Name = "Damaged?")]
        public bool RentalDamaged { get; set; }

        // Only meaningful when RentalDamaged is true
        [Display(Name = "Damage Incurred")]
        public string DamageIncurred { get; set; }

        // The name or identifier of the rental item
        public string Rental { get; set; }
    }
}

```

![Rental History: Create & Edit Pages]

### Style Create and Edit Pages

EF Core scaffolds CRUD pages into a solid foundation, but the real work on this story was on the front end. The designer had specific intentions around color, sizing, and layout. An interesting requirement was conditionally toggling a damage description field based on the RentalDamaged checkbox state, so that the field only appears when it's actually relevant to the user.

```html

    <!-- Rental + RentalDamaged side by side -->
<div class="form-group">
    <div class="row">
        <div class="col-auto">
            @Html.LabelFor(model => model.Rental, htmlAttributes: new { @class = "control-label" })
            <div>
                @Html.EditorFor(model => model.Rental, new { htmlAttributes = new { @class = "form-control" } })
                @Html.ValidationMessageFor(model => model.Rental, "", new { @class = "text-danger" })
            </div>
        </div>
        <div class="col-auto">
            @Html.LabelFor(model => model.RentalDamaged, htmlAttributes: new { @class = "control-label" })
            <div class="checkbox">
                @Html.EditorFor(model => model.RentalDamaged)
                @Html.ValidationMessageFor(model => model.RentalDamaged, "", new { @class = "text-danger" })
            </div>
        </div>
    </div>
</div>
```

The primary challenges for me were translating someone else's precise design vision into Bootstrap and CSS, and implementing the JavaScript toggle behavior cleanly. Both took more iteration than expected, but working through them built a much stronger understanding for how Bootstrap's utility classes interact with custom styles.

```javascript

// Toggle the DamageIncurred label based on checkbox state
// If undamaged, the field repurposes itself as a general "Notes" field
document.addEventListener("DOMContentLoaded", function () {
    let checkbox = document.getElementById('RentalDamaged');
    let label = document.querySelector('label[for="DamageIncurred"]');

    if (checkbox && label) {
        // Set initial label state on page load
        label.textContent = checkbox.checked ? 'Damages Incurred' : 'Notes';

        // Update label whenever the checkbox changes
        checkbox.addEventListener('change', function () {
            label.textContent = this.checked ? 'Damages Incurred' : 'Notes';
        });
    }
});

```

### Rental History: Index Page
With the model and Create/Edit pages in place, the next story was styling the Index page to display all current records pulled from the database. The primary challenge was translating the designer's visual reference into working Bootstrap, CSS, and Razor. I found something approximating comfort with front-end work on this story. I was able to navigate documentation and more than a few vintage Bootstrap tutorials to gain more confidence.

The most notable implementation details on this page were the conditional Font Awesome icons to visually indicate damage status, a Razor-driven conditional CSS class to grey out the damage description field for undamaged items, and a hover-triggered dropdown action menu for Edit, Details, and Delete. This allows for a clean UI while still providing all CRUD operations per row.



```cshtml
@* Iterate through each RentalHistory record *@
@foreach (var item in Model)
{
    <div data-rental="@item.Rental" data-damaged="@item.RentalDamaged"
         class="row mx-0 w-100 rental-history--row">

        @* Conditional icon — green check if undamaged, red X if damaged *@
        <div class="col-auto rental-history--rental-damaged">
            @if (item.RentalDamaged)
            {
                <i class="fas fa-times rental-history--icon-damaged"></i>
            }
            else
            {
                <i class="fas fa-check rental-history--icon-ok"></i>
            }
        </div>

        @* Rental item name *@
        <div class="col-auto rental-history--rental">
            @Html.DisplayFor(modelItem => item.Rental)
        </div>

        @* Damage description — greyed out via conditional CSS class when undamaged *@
        <div class="col rental-history--damage-incurred @(item.RentalDamaged ? "rental-history--damaged-text" : "")">
            @Html.DisplayFor(modelItem => item.DamageIncurred)
        </div>

        @* Hover-triggered dropdown — surfaces Edit, Details, and Delete without cluttering the row *@
        <div class="col-auto ml-auto rental-history--row-actions">
            <div class="dropdown">
                <button class="btn btn-secondary" type="button" data-toggle="dropdown"
                        aria-haspopup="true" aria-expanded="false">
                    &#8942;
                </button>
                <div class="dropdown-menu dropdown-menu-right">
                    <a href="@Url.Action("Edit", new { id = item.RentalHistoryId })" class="dropdown-item">
                        <i class="fas fa-edit"></i> Edit
                    </a>
                    <a href="@Url.Action("Details", new { id = item.RentalHistoryId })" class="dropdown-item">
                        <i class="fas fa-info-circle"></i> Details
                    </a>
                    <hr class="dropdown-divider">
                    <a href="@Url.Action("Delete", new { id = item.RentalHistoryId })"
                       class="dropdown-item dropdown-delete">
                        <i class="fas fa-trash-alt"></i> Delete
                    </a>
                </div>
            </div>
        </div>

    </div>
}
```

 Somewhere in my early coursework I learned that HTML is a markup language, not a programming language. It wasn't until this project that the distinction really clicked. Coming from a background in multiple languages, the contrast became hard to ignore during this project. HTML can only present data according to a fixed structure. It has no capacity to manipulate, sort, or make decisions about that data. No matter how thoughtfully the markup is organized, presentation is a very hard ceiling. The actual logic always comes from somewhere else. In this project we used Razor on the server side, and JavaScript on the client side. This project made that boundary feel intuitive rather than merely academic.


### Rental History: Index Page Sorting

The sorting story required adding client-side sort functionality to the Index page. We needed alphabetical, reverse alphabetical, damaged-first, and undamaged-first all without triggering a page reload. The front-end UI was already specified, so the work was purely in the implementation.

The biggest conceptual hurdle was DOM manipulation: understanding how to select the desired elements, reorganize them, and do it all within the right execution context. But the most memorable lesson came from a bug I am calling "the shallow copy problem."

My first instinct was to preserve the original row order by assigning the sorted array back to a new variable. But in JavaScript, assigning an array to another variable doesn't copy it. This order of operations causes both variables to point to the same underlying array in memory. So when I sorted, the "original" order was gone with it, making the reset option broken. The fix was a spread copy ([...gridRows]), which creates a true independent copy of the array.

This connected directly to something I had been working through in C#.  The distinction between references and values has been popping up throughout my time with C#. Further back to C++, where the distinction is always explicit. JavaScript abstracts it away just like C# does, but the underlying behavior is the same. Understanding it at the C++ level made the JavaScript version click faster once I knew what to look for.

```javascript
document.addEventListener("DOMContentLoaded", function () {
    // Capture original row order on page load for reset functionality
    let gridRows = Array.from(document.querySelectorAll(".rental-history--row"));

    const sortElement = document.getElementById("rental-history-sort");
    if (sortElement) {
        sortElement.addEventListener("change", function () {
            modelSort(sortElement.value);
        });
    }

    // Reinserts rows into the grid in the new sorted order without reloading the page
    function insertRows(rows) {
        const gridElement = document.querySelector(".rental-history--grid");
        rows.forEach(row => gridElement.appendChild(row));
    }

    function modelSort(value) {
        // Spread copy preserves the original gridRows order for reset —
        // a direct assignment would point to the same array in memory
        let rowArray = [...gridRows];

        switch (value) {
            case "2": // Damaged first
                rowArray.sort((a, b) => b.dataset.damaged.localeCompare(a.dataset.damaged));
                break;
            case "3": // Undamaged first
                rowArray.sort((a, b) => a.dataset.damaged.localeCompare(b.dataset.damaged));
                break;
            case "4": // A - Z
                rowArray.sort((a, b) => a.dataset.rental.localeCompare(b.dataset.rental));
                break;
            case "5": // Z - A
                rowArray.sort((a, b) => b.dataset.rental.localeCompare(a.dataset.rental));
                break;
            default: // Reset to original order
                break;
        }

        insertRows(rowArray);
    }
});

```


### Rental Photo: Entity Model
The RentalPhoto model serves a practical purpose. It needs to provide staff a fast reference for any rental item in their inventory. The design goal was again simplicity. We only capture only the bare essentials so the user can find what they need and move on. Like the RentalHistory model, [Display] annotations keep the auto-generated form labels readable for non-technical users.

The most notable property here is RentalPhotoFile, which stores the image as a byte[] rather than a file path. This means the photo lives directly in the database rather than on a file system, which simplifies deployment and keeps all rental data in one place.


```c#
namespace TheatreCMS3.Areas.Rent.Models
{
    public class RentalPhoto
    {
        // Primary key
        public int RentalPhotoId { get; set; }

        // Name of the rental item this photo belongs to
        [Display(Name = "Rental Name")]
        public string RentalsName { get; set; }

        // Drives conditional UI logic on the front end
        [Display(Name = "Damaged?")]
        public bool Damaged { get; set; }

        // Photo stored as a byte array directly in the database rather than as a file path
        [Display(Name = "Rental Photo File")]
        public byte[] RentalPhotoFile { get; set; }

        // Additional notes or context about the rental item
        public string Details { get; set; }
    }
}
```

### Rental Photo: Photo Storage & Retrieval
This story required the deepest back-end work of the project. The requirement was to store uploaded images as byte[] directly in the database and retrieve them for display on the front end. It was also my first time working with a byte[].  Getting there involved two distinct problems: converting an uploaded file into a storable byte array, and serving that byte array back to the view as a renderable image.The first hurdle was file validation. I needed to ensure only valid image files could be submitted before any conversion was attempted. The second was the conversion itself, which I solved with a BinaryReader helper method that reads the uploaded file's input stream into a byte array. Retrieval required a dedicated controller action, GetPhotoFile, that fetches the record by ID and returns the byte array as a file result. The view references a standard <img> src URL.

```c#
// Serves the stored byte array back to the view as a renderable image
public ActionResult GetPhotoFile(int id)
{
    RentalPhoto rentalPhoto = db.RentalPhotos.Find(id);

    if (rentalPhoto == null || rentalPhoto.RentalPhotoFile == null
        || rentalPhoto.RentalPhotoFile.Length < 1)
    {
        return HttpNotFound();
    }

    return File(rentalPhoto.RentalPhotoFile, "image/jpeg");
}

// Converts an uploaded image file into a byte array for database storage
private byte[] ConvertImageToBytes(HttpPostedFileBase file)
{
    using (BinaryReader br = new BinaryReader(file.InputStream))
    {
        return br.ReadBytes(file.ContentLength);
    }
}

```
The trickiest edge case came in the Edit action. When a user edits a record without uploading a new photo, the bound model arrives with RentalPhotoFile as null — which would overwrite and erase the existing photo on save. The fix was to use AsNoTracking() to fetch the current database record independently, then manually copy the existing photo bytes onto the incoming model before saving.

```c#
// POST: Rent/RentalPhotos/Edit/5
[HttpPost]
[ValidateAntiForgeryToken]
public ActionResult Edit([Bind(Include = "RentalPhotoId,RentalsName,Damaged,Details")]
    RentalPhoto rentalPhoto, HttpPostedFileBase rentalPhotoFile)
{
    if (ModelState.IsValid)
    {
        if (rentalPhotoFile != null && rentalPhotoFile.ContentLength > 0)
        {
            // Validate file type before attempting conversion
            if (!rentalPhotoFile.ContentType.StartsWith("image/"))
            {
                ModelState.AddModelError("RentalPhotoFile", "Please upload a valid image file.");
                return View(rentalPhoto);
            }

            rentalPhoto.RentalPhotoFile = ConvertImageToBytes(rentalPhotoFile);
        }
        else
        {
            // No new file uploaded — retrieve the existing photo from the database
            // using AsNoTracking() to avoid EF tracking conflicts on the bound model
            RentalPhoto currentPhoto = db.RentalPhotos
                .AsNoTracking()
                .SingleOrDefault(r => r.RentalPhotoId == rentalPhoto.RentalPhotoId);

            if (currentPhoto != null)
            {
                rentalPhoto.RentalPhotoFile = currentPhoto.RentalPhotoFile;
            }
        }

        db.Entry(rentalPhoto).State = EntityState.Modified;
        db.SaveChanges();
        return RedirectToAction("Index");
    }

    return View(rentalPhoto);
}


```

### Rental Photo: Create & Edit Pages

The Create and Edit pages for Rental Photo followed a similar structure to the Rental History forms, but with one important addition. It needed a file upload input for the rental photo itself. The key difference at the form level was specifying multipart/form-data encoding. This encoding was required any time a form submits binary data like an image file. Without it, the file data would not reach the controller.

The layout followed the same pattern as before: RentalsName and Damaged side by side, with the file input and Details field stacked below at full width.

```html
@* multipart/form-data encoding is required to transmit binary file data to the controller *@
@using (Html.BeginForm("Create", "RentalPhotos", FormMethod.Post, new { enctype = "multipart/form-data" }))
{
    @Html.AntiForgeryToken()
    <div class="form-horizontal rental-photo--form">
        <h4>Create Rental Photo</h4>
        <hr />
        @Html.ValidationSummary(true, "", new { @class = "text-danger" })
        <div class="rental-photo-form--fields">

            @* Rental name (wide) + Damaged checkbox (narrow) side by side *@
            <div class="form-group">
                <div class="row">
                    <div class="col-md-9">
                        @Html.LabelFor(model => model.RentalsName, htmlAttributes: new { @class = "control-label" })
                        @Html.EditorFor(model => model.RentalsName, new
                            { htmlAttributes = new { placeholder = "Rental Name...", @class = "form-control" } })
                        @Html.ValidationMessageFor(model => model.RentalsName, "", new { @class = "text-danger" })
                    </div>
                    <div class="col-3">
                        @Html.LabelFor(model => model.Damaged, htmlAttributes: new { @class = "control-label" })
                        <div class="checkbox">
                            @Html.EditorFor(model => model.Damaged)
                            @Html.ValidationMessageFor(model => model.Damaged, "", new { @class = "text-danger" })
                        </div>
                    </div>
                </div>
            </div>

            @* Native file input — accept attribute restricts selection to image files on the client side *@
            @* File validation is also enforced server-side in the controller *@
            <div class="form-group">
                <div class="row">
                    <div class="col-md-12">
                        @Html.LabelFor(model => model.RentalPhotoFile, htmlAttributes: new { @class = "d-block" })
                        <input type="file" id="RentalPhotoFile" name="rentalPhotoFile" accept="image/*" />
                    </div>
                </div>
            </div>

        </div>
    </div>
}
```

### Rental Photo: Index Page

The Index page displays all rental photo records as a responsive card grid. Each card shows the rental name, photo, and details, with CRUD actions tucked into a hover overlay to keep the UI clean. The search bar is wired in here as well, and conditionally hidden when the list is empty.
```cshtml
<div class="card-body text-center py-3">
    <h5 class="card-title">@Html.DisplayFor(modelItem => item.RentalsName)</h5>

    @* Request photo from controller if stored, otherwise show placeholder *@
    @if (item.RentalPhotoFile != null && item.RentalPhotoFile.Length > 0)
    {
        <img class="rental-photo-card--image"
             src="@Url.Action("GetPhotoFile", "RentalPhotos", new { id = item.RentalPhotoId })" />
    }
    else
    {
        <p class="card-text mx-2 text-muted">No image uploaded.</p>
    }

    @* CRUD actions revealed on hover — keeps the card UI uncluttered at rest *@
    <div class="card-img-overlay vstack d-flex flex-column align-items-center justify-content-center">
        <a class="edit-icon-text" href="@Url.Action("Edit", new { id = item.RentalPhotoId })">
            <i class="fas fa-edit"></i> Edit
        </a>
        <a class="details-icon-text" href="@Url.Action("Details", new { id = item.RentalPhotoId })">
            <i class="fas fa-info-circle"></i> Details
        </a>
        <a class="delete-icon-text" href="@Url.Action("Delete", new { id = item.RentalPhotoId })">
            <i class="fas fa-trash-alt"></i> Delete
        </a>
    </div>

    <p class="card-text mx-2 card-details rental-photo-details">
        @Html.DisplayFor(modelItem => item.Details)
    </p>
    <p class="card-text mx-3">Damaged: @Html.DisplayFor(modelItem => item.Damaged)</p>
</div>
```

The most interesting Razor detail on this page is the conditional image rendering. If a RentalPhotoFile exists in the database, the card requests it via the GetPhotoFile controller action; otherwise it falls back to a placeholder message. This keeps the page functional even for records created without a photo.


### Rental Photo: Index Page Search Feature

While the CSS and Bootstrap work on this project was valuable, client-side data manipulation is where my interests genuinely lie. This story required me to implement the search feature and became one of the more enjoyable stories of the Rental Photo section for me.

```javascript
// Real-time search filter for the Rental Photos index page
// Filters visible cards by matching input against both rental name and details
function searchRentalPhotos() {
    const input = document.getElementById('rental-photo-search-input');
    const filter = input.value.toUpperCase();
    const rentalPhotoList = document.getElementById("rental-photo--list");
    const rentalPhotoElements = rentalPhotoList.children;

    // .children gives us all card columns in a single collection —
    // allowing one loop to check both fields per card rather than two separate loops
    for (let i = 0; i < rentalPhotoElements.length; i++) {
        const nameElement = rentalPhotoElements[i].getElementsByTagName("h5")[0];
        const detailsElement = rentalPhotoElements[i].getElementsByClassName("rental-photo-details")[0];

        // Fall back to empty string if either element is absent
        const nameValue = nameElement ? (nameElement.textContent || nameElement.innerText) : "";
        const detailsValue = detailsElement ? (detailsElement.textContent || detailsElement.innerText) : "";

        // Show card if either field matches, hide it otherwise
        rentalPhotoElements[i].style.display =
            (nameValue.toUpperCase().indexOf(filter) > -1 ||
             detailsValue.toUpperCase().indexOf(filter) > -1)
            ? "" : "none";
    }
}
```

```cshtml
@* Hide the search bar entirely when there are no records to search *@
<div class="ml-auto rental-photo--search @(Model.Count() == 0 ? "rental-photo--hide" : "rental-photo--show")">
    <div class="search-container justify-content-center">
        <input id="rental-photo-search-input" type="text" class="form-control search-input"
               onkeyup="searchRentalPhotos()" placeholder="Search...">
        <i class="fas fa-search search-icon"></i>
    </div>
</div>
```

The search filters the visible cards in real time as the user types, checking both the rental name and the details field against the input. My first pass used two separate loops to check each field independently, but discovering the .children property of the card list opened up a cleaner approach. I was able to minimize redundancy and hopefully make the function easier to maintain down the line.

### BugFix

The final story was a dedicated pass for bug fixes and polish, and the majority of the issues were on the front end. This reflected where I struggled most throughout the project.

The most visible category of bugs involved CSS color and border behavior, and what made them particularly tricky was that they only manifested on one of the pages. The culprit in most cases was browser default styles silently overriding the custom styles I had written, specifically on focus and hover states. Without explicitly targeting those pseudo-classes, the browser applies its own styling. When the browser's default styling conflicts with the design spec, the result is a UI that looks unfinished in ways that are easy to notice but hard to pin down.

Tracking down which elements were affected and why required more deliberate use of the browser dev tools than at any other point in the project. Working through it pushed my comfort with the inspector considerably further, and the process of isolating each conflicting rule one at a time was a more methodical kind of debugging than I was used to from the back end.

It was a fitting end to the project. The debugging story reinforced the same lesson that had surfaced repeatedly throughout. I needed to keep learning that front-end work demands a level of specificity that back-end work often doesn't require. The compiler tells you when C# is wrong. CSS fails silently and keeps rendering something else.


### Future Improvements
Most of the improvements I would make on a second pass have less to do with the code itself and more to do with process.

The most impactful change would be establishing more direct communication with the UI designer earlier in each story. While I had static images as reference, this was a small project with a small team, and a lot of the front-end iteration time could have been reduced with a clearer shared understanding of design intent upfront. Static references leave a lot of room for interpretation, and a short conversation before starting a styling story is worth more than hours of trial and error after the fact.

And some of that trial and error was simply a matter of front-end proficiency on my part. CSS and Bootstrap are not necessarily newer territory for me, but certainly less comfortable territory. A portion of the iteration time with hover states, border behavior, and color conflicts reflected my learning curve as much as any ambiguity in the design spec. Both things were true at once.

On the technical side, the area I would most want to revisit is image storage and retrieval. Storing images as byte[] directly in the database works, and the implementation is correct. However, it is not the most scalable or maintainable approach for a production system. As the number of records grows, serving binary data directly from the database puts unnecessary load on it for something a dedicated file storage solution handles much more efficiently. A natural next step would be migrating photo storage to a service like Azure Blob Storage, keeping only a reference URL in the database and fetching the image from the blob store at render time. This could reduce database load, improve retrieval performance, and make the storage layer easier to maintain and scale independently.

## Conclusion

This project gave me very tangible experience of contributing to a shared codebase under real conditions, with real constraints, and alongside other developers working toward the same goal. Slotting into an existing project mid-stream, navigating someone else's design decisions, and writing code that others would have to read and maintain pulled my development skills up the ladder.

The technical growth was real. I came into this project with a stronger back-end foundation and left with a considerably better understanding of how the front end behaves. More importantly, I now feel more confident identifying why it fails the way it does, and how to close the gap between a designer's intent and a working implementation. Entity Framework, Razor, Bootstrap, and DOM manipulation all went from unfamiliar to functional over the course of these stories.

But the more lasting takeaway was process. Planning before coding, always adhering to maximum disclosure with minimum delay, understanding the full scope of a feature before writing the first line. Building this workflow shaped the quality of what got shipped. This project made clear that good software development is as much about how you work as what you build.




### Key Learning and Challenges-
- __Research & Self-Learning__:  I firmly believe that the will to solve a problem will carry me further than the tools available to solve it, and this project was no exception.
My biggest daily task was sifting through documentation in order to get a starting point for how the front end needed to be implemented. Each iteration presented new challenges that demanded close attention to detail.
- __Worked within the Scrum Framework__:While I have always worked professionally within a team, I had minimal prior development experience in a group setting. A structured framework of our project management still felt rather unfamiliar to me. However, strong time management and communication go a long way toward team cohesion, and I carried my share of the workload. Additionally, working on a fairly small team on a fairly small project also presented different communication challenges because of the budget constraints that were all new to me.
- __Full-Stack Development__: This was the first C# .NET project where I felt I used every tool at my disposal. I gained practical knowledge in managing control flow and deliberately manipulating data, while maintaining consistent attention to detail on the front end in service of the user experience.
- __Problem Solving and Debugging__:  Experience is something you gain immediately after you need it. I have considerably more experience than a few weeks ago.  Working through CSS conflicts, browser default overrides, and Bootstrap behavior taught me a lot about how HTML and Bootstrap interact. What stood out most was the sheer depth of work the Bootstrap team has put into the framework. I did not appreciate the breadth of utility classes, the responsive grid system, and the component library. This project also highlighted how much of that infrastructure I previously took for granted. Learning to work with the framework deliberately, rather than around it by instinct, was one of the more practical skills I took away from this project.

_Jump To_: [Project Overview](#project-overview) | [Technologies Used](#language-c) | [Key Features](#key-features) | [Rental History: Entity Model](#rental-history-entity-model--crud-setup) | [Rental History: Index Page Sorting](#rental-history-index-page-sorting) | [Rental Photo: Storage & Retrieval](#rental-photo-photo-storage--retrieval) | [Rental Photo: Search Feature](#rental-photo-index-page-search-feature) | [Debugging & Cleanup](#bugfix) | [Future Improvements](#future-improvements) | [Conclusion](#conclusion)

