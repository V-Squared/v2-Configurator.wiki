Simplicity is key
========
Traditionally, putting together a fully custom build Computer was complicated and as such it was reserved either for experts or for those who bring a lot of time to learn the specific know how. 

The ViDock Mini configurator instead allows anybody with basic computer knowledge to put together their own system thanks to:

1. Ready made configurations
2. Reducing the number of choices to a manageable number
3. Reduce number of options per part
4. Clean top down approach
5. Offer relevant information to make the choice per part
6. Grouped folding
7. Same function looks the same
8. Easy to understand all costs
9. Limit Analyzer
10. Share configurations
11. Save configurations
12. Powerful Summary
13. Shipping Costs
14. Check Out


## 1. Ready made configurations
We will implement Ready Made Configurations only in stage 2. Once available it will be the first thing the customer uses in the configurator.

The customer knows what he wants to use the computer for. So we structure all offerings into 8 Use Cases, and within each use case there are different Computer types.

- **Example for Use Cases:** Photography, Gaming
- **Computer Types in Photo:** Workstation, Power Workstation, Server, Presenter

Ideally the customer is done with one button click. For the rest he can double check the parts of the configuration, or possibly tweak them. The Summary makes this check especially fast.

For more details → https://trello.com/c/fJIG7M50/118-ready-made-configurations

We should smartly use the method of implementation of this feature so we can reuse it in → "11. Save configurations"


## 2. Reducing the number of choices to a manageable number
This is very important and very complex. HC is restructuring the configurator to greatly reduce the number of choices. E.g. by introducing 3 Mini models instead of one, we now can remove the choices of cables. Each model comes with the right cables. This was a great simplification to the user. Implementation for Lukas will be by implementing the new content as developed by HC.


## 3. Minimize number of options per part
Lets take CPU as an example. There are over 100 different CPU types shipping today. By making smart picks we will offer the same coverage of use cases and speed and cost ranges with 7 CPUs versus 100 CPUs. To pick your CPU out of 7 is way easier than to pick it out of 100.


## 4. Clean top down approach
The configurator is about making choices. A lot of choices inform and change other choices. To greatly simplify this complexity of dependencies to the user, we structure the configurator to have a clean top down approach. The big choices come first. Based on each upstream choice we limit the offerings in the downstream to only those that would work with the upstream choice.

### Example 1: CPU Cooler
- If you pick the 2L Case, then only cooler that fit in 2L are shown
- If you pick the 4L Case, then only cooler that fit in 4L+ are shown

### Example 2: CPU
If you picked a 25W CPU cooler, only CPUs up to 25W are shown. If you picked a 35W CPU cooler, only CPUs up to 35W are shown, if you picked a 55W cooler ... you get the picture ...



## 5. Offer relevant information to make the choice per part
1. Your Choice (Radio Buttons with cost information)
2. Comparison Table (Concise specs side by side)
3. Advice (When to use which one)
4. Gallery (Similar to newegg)
5. Datasheet (detailed specs, one product per spec sheet)
   - On our products we show data sheet inline
   - on 3rd party products we link to external data sheet
6. Interfaces (Illustrations for each Interface)


## 6. Grouped folding
- Grouping simplifies complexity
- Grouping is essential to have meaningful sub total costs
- Grouping allows navigation by zooming in and zooming out


## 7. Same function looks the same
If two things are doing the same thing, they are designed the same way. The same way within the configurator and the same way to common agreements how such a functions should look.

### Benefits
- Easier to understand for the user
- Less code to write for programmer

### Items we are simpliftying this way
- Outside Fold looks similar to inside fold and look like other accordions
- Buttons in different places look the same and look like other buttons


## 8. Easy to understand all costs
### Total cost comparison
The total cost features of the configurator makes it easy for the customers who want to compare cost of ViDock with a ready build OEM option, such as a Mac Mini.
### Village Cost
Easy to keep an overview on the cost payable to us.


## 9. Limit Analyzer
Say you are in "Computer Part►CPU". You want to use an i7 Quad Core, but it is not in the list (or ghosted). When you click the Limit Analyzer, it will tell you that you that quad core is not available, because you have chosen a 35W CPU cooler and i7 Quad Core requires > 45W. In this particular case you would go to the CPU Cooler section, where no CPU Cooler > 35W is shown. You click the Limit Analyzer and it will tell you that no CPU Cooler > 35W will fit into 2L Housing. If you must have a bigger CPU Cooler, you need to choose 4L+ Housing!


## 10. Share configurations
A computer configuration is very important. Who is skilful likes to share it with those needing help. Who is not so experienced, likes to share it for review. The sharing functions makes it very easy to do. A Shared configuration is in essence the Summary as a standalone HTML page. It is different to a Saved Configuration which is a JSON file that can not be used unless you load it into the Configurator. 


## 11. Save configurations
If someone makes a full custom config, he will need to put serious time into it and may not be able to finish all work in one session. With save config he can save his work (in a JSON file) and continue another day. This function could be a lot of work to implement. However, if we choose smartly the method in "1. Ready made configurations" then we can reuse the code of that feature and it is not much work.


## 12. Powerful Summary

### Village Total
- all Village Parts are in the Village Cart List
- this list as a sub total

### 3rd Party Total
- all Village Parts are in the 3rd Party Cart List
- this list as a sub total

### Links to configurator parts
Each part line item in each list is a link. When you click it you jump directly to the part in the configurator. If needed its encapsulating section is automatically unfolded. This way the list helps navigation in a great, simple and intuitive way!

### Same Grouping
The Configurator is handling so many parts that without grouping the user looses overview. The Summary applies the same grouping as the configurator itself.

### Performance Summary
This is not related to the parts the computer is made off, but rather what performance is achieved with the parts. It lists things like: CPU Index, Disk Index, GPU Index.

For more details → https://trello.com/c/P7HbiWIE/161-9-your-computer-summary-section-performance

### Shipping Cost Summary
- Total Weight
- Shipping Costs
- Import Tax Cost
- Import Customs Duty Cost
- Total Shipping and Import Cost

For more information see below → "13. Shipping Cost" 

### Check Out Button
By pressing this button you transfer all items in the Village Cart into the cart of the final shop. First shop supported is Indiegogo, next shop is our own online shop. For more details → "14. Check Out" below

### Share Button
Create an HTML page of the Summary List in a form that is easy to share. For more information see above → "10. Share configurations"

### Save Button
Saves the configuration in a JASON file, so it can be loaded another time. For more information see above → 11. Save configurations


## 13. Shipping Costs
To determine total shipping cost is quite complex. They are comprised of the following sub totals:

- Total Weight
- Shipping Costs
- Import Tax Cost
- Import Customs Duty Cost
- Total Shipping and Import Cost

Algorithm: Each part need to contain the weight data. All wights of the parts in the list need to be added up. The customer has provided the destination country. Next the code looks up the cost for this much weight to that country. Next the total cost of all parts is added up with the shipping fee. Next VAT rate for the destination country is looked up and multiplied with the running total. Next customs fee is looked up and multiplied with the running total. This then makes the total.

We also need to differentiate two cases:

1. Customer pays all shipping related costs to us and we use a forwarder who imports the shipment for the customer. This is true for USA and Europe
2. Customer only pays only the shipping cost to us. We announce him how much he will have to pay additionally in his country to import the goods.


## 14. Check Out

### Purpose of check out
Once you are satisfied with the configuration then you want to move on and buy the parts. For this purpose the check out transfers all items from the configurator cart into the cart of the final shop.

### Check Out to Indiegogo
This is implemented first. A sure fire way but more work for the customer is to create a link, which the customer needs to click one by one to go to the Indiegogo perk and from there it is placed into the Indiegogo cart. A better way would be if we can place all the items in the Indiegogo cart directly. Once we work on implementation of the check out we will ask Andrew for help.

### Check Out to our shop
We will need this to work after campaign ends. We will continue to sell all parts in our shop. So check out will then place all items into the Village Online Shop cart. Our online shop is Virtue Mart Shop which runs on our production server and we have full access to it.


Elegant and functional Layout
========================
- Use Uber Theme and Bootstrap Theme
- Enough White Space
- Take time to layout and review layout
- Full responsive design, works on all sizes, from mobile to big screen
- completely consistent with the rest of our new site


Guides to creating content
======================

## Offer Information to make decisions
The configurator is to put together your system. Choices have to be made. The configurator offers as much help as possible to make the choices including ready made configuration as starting point and to some people it is all they need.

## Offer information on cost
As succinct as possible, as structured as possible and as much as is needed. Current conclusion is to build two shopping lists: a) with us b) with 3rd party. Each item is shown as well as sub total and total. Additionally later costs for tax, customs and shipping will be shown.

## Do not offer Product Information
Lets not create redundancy! Product information is offered in the Indiegogo Campaign and in more depth on the product pages.


Development in Stages
====================
This is a big project. We break it down into stages → https://trello.com/c/8yBXz2lR/169-stages-vidock-mini-configurator. Once everybody agrees to this new configurator project description, we will need to update the stages. Right now just take away the idea that we will not build in all features in one shot.


The Configurator in the big picture
===========================
This year ViCase (formerly known as ViDock Mini) will be our big and possibly only money maker. We are focusing all our energy into ViCase. The configurator is very important to the success of ViCase.

The configurator is not a replacement to our online shop. It is an addition to the shop. It works the same way as we use it now to be an addition to the cart system of Indiegogo. After you configure your computer you have a cart. You then can check out the cart either with Indiegogo or later with our own shop. With one press of a button you transfer all items in the configurator cart into the shop cart.


Keeping the project manageable
================
## Problems

**Complexity:** The configurator code is already 1000 lines and this is just the beginning. Complexity will become a problem if we do not improve the structure.

**Separating code from content:** Right now HC writes content in Trello and Lukas adds it in the code. This is inefficient for both. It will get even more inefficient with increased size and finally it will get 100% inefficient for Lukas once coding is finished but content needs to be maintained.

## Solution: Content in external HTML
Separation of code and content is done by placing all content in folders in HTML files. This way Hubert (Product Marketing) can work on content without bothering Lukas (Software Development). 

## Development platform
Install XAMPP on Lukas' development computer. Make the folder structure identical to that on the /beta/ site. Make links relative. This way the whole project can be transferred to the production server without any change.

## Standardized parts data structure
**Benefits:** It makes everything easy: Short and reusable code, short documentation, fast implementation, fast learning.

**How to:** All configurator data is in one folder on the server. Every part has a corresponding parts folder in the configurator folder. Each part in the configurator has 6 (foldaway) standard elements: ( 1. Comparison Table | 2. Advice | 3. Gallery | 4. Your Choice | 5. Datasheet | 6. Interfaces ). Each element has again its corresponding folder within the corresponding parts folder. In the most simple implementation, this folder contains the HTML content as .html file. It will be simply included in the configurator in the right place. The parts folder can contain supporting files, such as visuals.


# Reference
## Management
- [V²Trello►V²Configurator►Simplicity is key](https://trello.com/c/eaLUI4wl/15-ntro-v-configurator-v0-1-aka-simplicity-is-key)


## Configurator Examples
- [Mac Mini Configurator](http://store.apple.com/us/buy-mac/mac-mini?product=MGEM2LL/A&step=config#hardware)
- [Cirrus7-One Configurator](http://www.cirrus7.com/mini-desktop/cirrus7-one.html?options=cart)
- [Puget System ►EchoII Configurator](http://www.pugetsystems.com/nav/echo/II/customize.php)
- [MiniPC.de►Configurator](http://www.minipc.de/configurator/intel_mini_itx)
- [Dell Inspiron](http://www.dell.com/us/p/inspiron-3646-small-desktop/pd?oc=fdcwnt7101h&model_id=inspiron-3646-small-desktop)
- [Atelco PC Configurator](http://www.atelco.de/en/pcconfigurator.jsp?pcConfigurator.step.1=1)
- [Game PC Configuration on a Mega Configurator](http://www.gamepc.com/shop/custom.asp?MSCSProfile=95385A1F52DEA1A229D5B3754205446418FA552B1566237D09849CC014A011DA19ADA2AFA2C8505C7B319D12496ED3F53FBBB4EEE67F27131A197F1CE057BF9A7DA0526AC5C578620529460C607CCDB59CE47AD3F3DCF2E810F599635875DD3A8510B5694C7280C34566A286E0BB2EAFEBF620DEFA529EEC14E96894F011FD9A61CBFDBB7682FFD5)
- http://cpuboss.com/cpus/Intel-Core-i7-4510U-vs-Intel-Core-M-5Y70