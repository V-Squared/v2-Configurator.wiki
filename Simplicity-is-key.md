## Simplicity is key

The key mission of a configurator is to make putting together a system really easy for the customer, whereas without the configurator he would be lost.

This is a tough to reach goal, but if you fail sails will plunge.


## These are design goals
This Article is expressing our design goals. To be our true north in development of the V²Configurator. Not all features will be implemented yet. To understand what is already working and what not, please visit → [Releases](https://github.com/V-Squared/v2-Configurator/wiki/Releases)


## Principles of Simplicity explained via Case Study
In this chapter we describe the design goals of the Configurator and how to help the user by the Case Study of ViCase:

### The ViCase Case Study
ViCase is a DIY Computer Case that the customer can configure. ViCase itself has lots of configuration options. It also comes with complex accessories, that again have lots of options. And to make things even more complicated, a DIY Computer Case without all the computer parts such as CPU and memory is useless. So to lower the entry barrier the ViCase Configurator even offers configurations for third party PC parts. Since users need computer at different performance and cost breaks, there is a list of read made configurations available, to get the user started. It is always easier to modify a base configuration than to build a configuration from scratch.

Traditionally, putting together a fully custom build Computer was complicated and as such it was reserved either for experts or for those who bring a lot of time to learn the specific know how. 

The V²Configurator with the ViCase Jason file instead allows anybody with basic computer knowledge to put together their own computer system.

For more information on the Case Study ViCase → [Real World Case Study](https://github.com/V-Squared/v2-Configurator/wiki/End-to-End-Examples)

## 16 Principles that make using the V²Configurator easy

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
15. Elegant and functional Layout
16. Guides to creating content


## 1. Ready made configurations
Ready Made Configurations is the first thing the customer uses in the configurator. 

### 4 Choices

When a customer wants to buy a computer, he has a concrete idea about the performance / price break. We offer for choices:

1. Entry Level Performance
2. High Performance
3. Ultra Performance
4. Extreme Performance

If the customer knows what level he need and he does not want to further customize he is done with one click. The Summary makes it fast to check what he got and to check out.

For most users of course the Ready Made Config is the starting point of customization.

### Comparison Table
Compares the features of the 4 Choices

### Advice
Gives advice to the less experienced users which performance level is right for her.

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


## 15. Elegant and functional Layout
- Use Uber Theme and Bootstrap Theme
- Enough White Space
- Take time to layout and review layout
- Full responsive design, works on all sizes, from mobile to big screen
- completely consistent with the rest of our new site


## 16. Guides to creating content

### Offer Information to make decisions
The configurator is to put together your system. Choices have to be made. The configurator offers as much help as possible to make the choices including ready made configuration as starting point and to some people it is all they need.

### Offer information on cost
As succinct as possible, as structured as possible and as much as is needed. Current conclusion is to build two shopping lists: a) with us b) with 3rd party. Each item is shown as well as sub total and total. Additionally later costs for tax, customs and shipping will be shown.

### Do not offer Product Information
Lets not create redundancy! Product information is offered in the Indiegogo Campaign and in more depth on the product pages.



# Reference
## Management
- [V²Trello►V²Configurator►Simplicity is key](https://trello.com/c/eaLUI4wl/15-ntro-v-configurator-v0-1-aka-simplicity-is-key)

