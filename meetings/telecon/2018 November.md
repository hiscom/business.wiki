# HISCOM Teleconference November 2018

### Minutes

## Attendees

- Gill Brown (Brisbane)
- Ainsley Calladine (Adelaide)
- Anne Fuchs (Canberra)
- Shelley James (Sydney)
- Niels Klazenga (Melbourne)
- Donna Lewis (Darwin)
- Laurence Paine (Hobart)
- Ben Richardson (Perth)
- Ely Wallis (ALA Collections Community Engagement Manager, Melbourne)
- Aaron Wilton (Christchurch)

## Apologies

- Wayne Cherry (Sydney)

## TDWG/SPNHC Update

Niels organised an Audubon Core workshop and Greg, Anne and Niels
organised a Names for Biodiversity workshop in the TDWG program. At the
latter workshop the TDWG Taxonomic Names and Concepts Interest Group was
re-convened. Its main aim is to come up with a modern replacement for
the Taxonomic Names and Concept Schema (TCS).

Aaron helped to organise a SPNHC symposium in which a proposal was
discussed for a ‘Collection Managers’ group in the Australasian region
to discuss practises, provide professional development and training
opportunities. This group would complement the work of MAHC.

ALA had a big presence at the conference. Nick was heavily involved in
the Living Atlases Community workshops; Peter Brenton co-organised a few
workshops and symposia on Citizen Science; Peggy Newman organised a
workshop on standards for bio-logging data, which lead to the
establishment of a new interest group; Lee Belbin was heavily involved
in the data quality workshops (with Arthur Chapman). Ely and Lee gave
one of the keynote addresses. Their keynote commemorated John Lasalle.

## GBIC2 Update

“Can we build some common global infrastructure so we don’t all have to
do it separately?”

There was agreement at the meeting that this would a worthy objective,
but more work was required to develop the mechanism(s) by which it could
work. A summary of key points is to be published from the meeting.
Kevin's write-up is available on HISCOM’s Google Drive. Anne expressed
the view that it is a great idea but the biggest blockers are our own
organisations’ ability to fund, invest and agree to infrastructure
outside their control.

## GDA2020 Datum

Geoscience Australia has [*updated its advice for use of
GDA94*](http://www.ga.gov.au/scientific-topics/positioning-navigation/geodesy/datums-projections/gda2020)
to note that geographical coordinates referenced to GDA94 will have
moved around 1.8m in a north-easterly direction by 2020. They recommend
moving to GDA2020. [*A second stage
implementation*](http://www.ga.gov.au/scientific-topics/positioning-navigation/datum-modernisation)
will allow the use of a time-dependent reference frame, one in which
coordinates change with time. This is an optional feature of GDA2020,
and may not be necessary for the satisfactory resolution of Herbarium
specimen locations, as few specimens are collected with an accuracy that
would make very high-precision calculations necessary.

The ALA has expressed the view that it is not a major issue for them as
aggregators as they expect tools will be available to handle the
conversions.

**HISCOM Recommendation**: No urgent need to change anything when
sending data, as it is already a requirement that the datum be provided
with a geographical coordinate. Herbaria should check that suitable
tools are available to support GDA2020 before switching to or
encouraging use of that datum.

## HISCOM wiki

Discussed moving the wiki to HISCOM’s Business Github repository.
[*Niels had trialled this
before*](https://hiscom.rbg.vic.gov.au/wiki/HISCOM_AGM_2016_Brisbane#HISCOM_wiki_.28Niels_Klazenga.29)
but now has more experience to successfully migrate. The task requires
(a) moving the wiki (approximately 1 days work) and (b) tidying up,
which could be done by all.

**Action**: [*Ben to publish these teleconference minutes in the
Business repository.*](https://github.com/hiscom/business/issues/80)

**Action**: [*Niels to have a go at loading the site into Github (for
next meeting).*](https://github.com/hiscom/business/issues/81)

## AVH web site / CHAH web site

There is a working group, lead by John Huisman, which will meet in two
weeks’ time.

## CHAH directions

### Images

There are a number of outstanding questions/requirements/issues with
delivery of images into the ALA and successfully linking to associated
resources ie. AVH, Floras, etc.

Gill has trialled Cloudstor as a solution to provide images to the ALA
and was able to get specimen and field images linked into their eFlora
project, but there was a problem with ALA pulling images from CloudStor
that needs to be resolved before this can be offered as a reliable
pipeline.

**Action**: Ely to forward to ALA developers to solve.

A similar set of images and issues exist for the Australian Plant Image
Index which contains images that relate to specimens, field images, taxa
and the Australian Seed Bank Portal.

**Action**: [*HISCOM to document the community’s requirements for
linking images*](https://github.com/hiscom/business/issues/82), to
occurrence records, work with ALA to develop a solution for this and
provide result to CHAH for their approval.

There are a number of outstanding Github issues on this subject and
HISCOM members are unsure of the resolution of many of them.

**Action**: HISCOM members to document actions in [*HISCOM’s Business
repository in Github*](https://github.com/hiscom/business) *with links
to resources documenting the outcome upon closing an action*. [*HISCOM
resolved in
2016*](https://hiscom.rbg.vic.gov.au/wiki/HISCOM_AGM_2016_Brisbane#HISCOM_wiki_.28Niels_Klazenga.29)
to use Github’s Issues feature to manage its actions, but part of the
reason we have not been able to make ground on specimen images is our
own workflow when documenting and closing actions. All HISCOM members
are welcome to contribute to actions.

### DNA data

**Action**: [*HISCOM to document the community’s requirements for
linking DNA data*](https://github.com/hiscom/business/issues/84) to
occurrence records in a similar manner to the above document for
specimen images.

### Phenotypic data

**Action**: [*HISCOM to document the community’s requirements for
linking to phenotypic (trait)
data*](https://github.com/hiscom/business/issues/85) in a similar manner
to the above document for specimen images.

### Annotations

**Action**: [*HISCOM to document the community’s requirements for
linking to annotations*](https://github.com/hiscom/business/issues/86)
in a similar manner to the above document for specimen images.

## NSL Update

The following major pieces of work has been or is being undertaken on
the NSL infrastructure and data.

-   Working ‘tree editor’ has been delivered that can maintain a
    taxonomy/classification for a purpose. APC is not being edited using
    this module. Provides for draft trees, comparison of tree versions,
    identification of anomalies, review of changes etc. Currently work
    is being done to merge multiple drafts or taxonomies.
-   Working on an output that displays output in a ‘Flora’ style
-   The new search has been included in the ‘name editor’ for further
    testing. It has been written with graphql which will allow other
    services to query the NSL data independently.
-   Niels is about to commence work on including Fungi into the NSL
-   Working with the Department of Agriculture and Water (DAWR) to host
    their names and taxonomy of taxa of biosecurity interest. It is
    being called the National Exotic List (NXL). DAWR have loaded Virus
    (ICTV), Bacteria (ICNP) and Plants (ICN). Working on loading
    Zoological (ICZN) and modifying display of ICZN data to conform with
    communities’ requirements.

Plan to upgrade software and continue work on the above for the next
period.

## Decadal Plan implementation plans

Had a chat with Kevin regarding whether HISCOM could be involved in
writing implementation plans for the Decadal Plan. Given the amount of
work being shouldered by HISCOM members, Ben’s thought were that these
plans could be written as publishable papers with demonstration software
developed to substantiate arguments. This does a couple of things: (a)
gives those writing the papers a formal publication, (b) might help the
get the paper written – because we’re all busy.

Comment was also made that it was hoped that the Decadal Plan would
bring resources into the industry, rather than increase the load on the
current staff of collections institutions.

Discussion was held over for the next meeting.
