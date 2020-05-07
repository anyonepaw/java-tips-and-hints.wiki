## Java stream filter null pointer issue 

The issue was: I was using .isEmpty() on a null object. I had to use StringUtils.isEmpty() method:

    services = services.stream().filter(service -> (StringUtils.isEmpty(service.getType()) || 
      service.getType().equals(type))).collect(Collectors.toList());`

Solution:

    public long getEmailsByOneTemplate(LocalDate startDate, LocalDate endDate, String template) {
        final List<T> allBySentBetween = convertDatesAndGetSurveys(startDate, endDate);
        return allBySentBetween.stream()
                .filter(s -> !(StringUtils.isEmpty(s.getT().getTid())))
                .filter(s -> s.getT().getTid().equals(template)).count();
    }

https://stackoverflow.com/questions/39654338/java-stream-filter-null-pointer-issue