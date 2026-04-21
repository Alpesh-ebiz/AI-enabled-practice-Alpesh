# Implementation Outline

### Frontend Implementation

- Add small section right side of PR title to show Label and it's corresponding color code and file is located at the `src/components/PullRequests/listPullRequests.tsx`
- Make it responsive for mobile view where we only show color indication and hide the label.
- color name or color code comes from backend and use it dynamically in css for color indication and same color is used for label as well.

### Backend Implementation

- `pull-request-ms` microservice who holding Pull Request related Controllers and Pull Request controller holding pull request related APIs located at `pull-request-ms/src/apps/feature/pull-request/controllers/pull-request.controller.ts`.
- Update existing `list pull requests` APIs to send Label and color name/color code for each PR in response.
- Create new service to decide Label and color for each PR, this service should accept PR ids and check status of PRs and generate Label and color code and return it.

### Integrate new Changes and test & verify

- use newly passed attributes from list pull request API for label and color code in frontend.
- write test-cases in both frontend and backend.