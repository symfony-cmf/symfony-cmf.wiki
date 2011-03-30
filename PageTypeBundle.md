You can store different document types in the menu tree. Phpcr-odm already stores the type handle into the node to map back to the document class name.

The goal is to have a PageType controller that can be configured to select a symfony2 controller (service) based on a property of the entry, or lacking that on the class of the menu entry. This allows to show different content differently and to add "applications" into the cms tree.

Of course you can always define some routes in your routing.yml to point to specific controllers before the generic route which maps into the PageType controller.


    public function showAction($path)
    {
        $dm = $this->container->get('doctrine.phpcr_odm.document_manager'); // or better injected ...
        $page = $dm->find($path);
        if ($page == null) {
            throw new NotFoundHttpException();
        }
        if ($page->hasProperty('cmf:serviceid')) {
            $serviceid = $page->getPropertyValue('cmf:serviceid');
        } else {
            $serviceid = get_class($page);
        }
        if (! isset($this->mapController[$serviceid])) {
            throw new NotFoundHttpException("No controller for $serviceid");
            //or have a generic default controller
        }
        list($servicename, $servicemethod) = $this->mapClassController[$serviceid];
        $service = $this->container->get($servicename);
        if ($service == null) {
            throw new NotFoundHttpException("No service $servicename");
        }
        return $service->$servicemethod($page);
    }
